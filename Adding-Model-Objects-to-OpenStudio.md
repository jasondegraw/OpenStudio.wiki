> [Wiki](Home) ▸ **Adding Model Objects to OpenStudio**

### Contents
1. [Design Your Work](#1-design-your-work)
2. [Editing the OpenStudio IDD](#2-editing-the-openstudio-idd)
3. [Model Object Source Code Files](#3-model-object-source-code-files)
    1. [Header Files](#31-header-files)
    2. [ObjectName.cpp](#31-objectname.cpp)

## 1. Design Your Work
The first step in adding a new model object to OpenStudio is to think about what the object will do.  Think about why the object is being added, what OpenStudio user interfaces the object can be accessed from, what other objects the new object will have to interact with, and what special functionalities or operations will the new object need.  The whole purpose of the OpenStudio object model is to provide intelligent access to the OpenStudio model - this step is where we need to think about what intelligence this new object needs.  A design document should be developed which describes what fields the new object will have, what special methods it will have, and how the user will interact with the object in the OpenStudio user interfaces.  This document does not have to be very formal or in depth, a member of the OpenStudio team can help to review and refine this design.  Only after thinking through the initial design should you proceed to the next steps which implement that design.

## 2. Editing the OpenStudio IDD 
EnergyPlus uses an .idd file that describes the fields that each object has, what can go in those fields, and provides defaults.  OpenStudio also has an .idd file that serves the same purpose; however, the EnergyPlus and OpenStudio .idd files aren't the same.  Thinking through what fields each object has (e.g. the data that is saved in an OSM file) is an important part of the design of a new OpenStudio object.  In many cases the new OpenStudio object will have very similar fields to an EnergyPlus object.  However, there are also cases where the OpenStudio object does not need certain fields, needs additional fields, or the object does not correspond to an EnergyPlus object at all!  Thinking about these concerns in the design is very important because if the fields of an OpenStudio object change the model object will need to be changed and code will have to be implemented to version translate old versions of the object to the new version.
Once the object design is complete and all the fields are known, we can add a definition of the new object to the OpenStudio.idd file.  Depending on how similar the object is to an existing EnergyPlus object it may be useful to copy the IDD entry for the EnergyPlus object to use as a starting point for the OpenStudio IDD object.
 
The OpenStudio.idd can be found at:

    openstudiocore\resources\model\OpenStudio.idd

Some particular notes:

* OpenStudio idd objects are prefixed with OS: 
* OpenStudio idd objects have a **handle** field as the first field, you can copy this from another OpenStudio IDD object to the top of the new IDD object
* If you used an existing EnergyPlus IDD object as a starting point you will have to update field numbers as field indices change
* OpenStudio tracks node names so you must add the "\reference ConnectionObject" to the name field of HVAC components and "\object-list ConnectionNames" to nodes

The last item means that this field in the EnergyPlus idd

    A4, \field Air Outlet Node Name
        \required-field
        \type node

will look like this in the OpenStudio idd:

    A3, \field Air Inlet Node Name
        \required-field
        \type object-list
        \object-list ConnectionNames

Below is an example of the same object in the Energy+.idd and the OpenStudio.idd file.

The Energy+.idd:

    Fan:ConstantVolume,
      \min-fields 9
      A1, \field Name
          \required-field
          \reference Fans
          \reference FansCV
          \reference FansCVandOnOff
          \reference FansCVandVAV
          \reference FansCVandOnOffandVAV
      A2, \field Availability Schedule Name
          \required-field
          \type object-list
          \object-list ScheduleNames
      N1, \field Fan Efficiency
          \type real
          \default 0.7
          \minimum> 0.0
          \maximum 1.0
      N2, \field Pressure Rise
          \units Pa
          \ip-units inH2O
          \required-field
      N3, \field Maximum Flow Rate
          \units m3/s
          \minimum 0.0
          \autosizable
      N4, \field Motor Efficiency
          \type real
          \default 0.9
          \minimum> 0.0
          \maximum 1.0
      N5, \field Motor In Airstream Fraction
          \note 0.0 means fan motor outside of air stream, 1.0 means motor inside of air stream
          \type real
          \default 1.0
          \minimum 0.0
          \maximum 1.0
      A3, \field Air Inlet Node Name
          \type node
          \required-field
      A4, \field Air Outlet Node Name
          \type node
          \required-field
      A5; \field End-Use Subcategory
          \type alpha
          \retaincase
          \default General

The same object in the OpenStudio.idd:

    OS:Fan:ConstantVolume,
      \min-fields 10
      A1, \field Handle
          \type handle
          \required-field
      A2, \field Name
          \type alpha
          \required-field
          \reference Fans
          \reference FansCV
          \reference FansCVandOnOff
          \reference FansCVandVAV
          \reference FansCVandOnOffandVAV
          \reference ConnectionObject
      A3, \field Availability Schedule Name
          \type object-list
          \required-field
          \object-list ScheduleNames
      N1, \field Fan Efficiency
          \type real
          \minimum> 0
          \maximum 1
          \default 0.7
      N2, \field Pressure Rise
          \type real
          \units Pa
          \ip-units inH2O
          \default 250.0
      N3, \field Maximum Flow Rate
          \type real
          \autosizable
          \units m3/s
          \minimum 0
      N4, \field Motor Efficiency
          \type real
          \minimum> 0
          \maximum 1
          \default 0.9
      N5, \field Motor In Airstream Fraction
          \note 0.0 means fan motor outside of air stream, 1.0 means motor inside of air stream
          \type real
          \minimum 0
          \maximum 1
          \default 1.0
      A4, \field Air Inlet Node Name
          \type object-list
          \required-field
          \object-list ConnectionNames
      A5, \field Air Outlet Node Name
          \type object-list
          \required-field
          \object-list ConnectionNames
      A6; \field End-Use Subcategory
          \type alpha
          \retaincase
          \default General

Note that the OpenStudio object's first field is a handle field and that all of the A fields are renumbered.

Once you have completed the IDD entry for your OpenStudio model object you will need to build the OpenStudioCore project.  This is because a code generation step parses the IDD and creates source files that change whenever the OpenStudio.idd file is updated.

## 3. Model Object Source Code Files
OpenStudio model objects are written using a "pointer to implementation" or pImpl idiom.  This means that each model object has a public wrapper class (which is what other people will use when programming with your model object) and a hidden impl class that actually modifies the data for the model object.  Multiple public wrappers may point to the same hidden impl class. The source code for a model object is divided into 3 main files:

* ObjectName.hpp – public wrapper interface declaration 
* ObjectName_Impl.hpp – hidden impl interface declaration
* ObjectName.cpp – implementation code for public wrapper and impl 

### 3.1 Header Files
ObjectName.hpp and the ObjectName_Impl.hpp files contain the declarations of the methods that the object has.  For example, FanConstantVolume has methods like this, which return the fan efficiency as a double (number):

    /** Returns the value of the FanEfficiency field. **/
    double fanEfficiency();

FanConstantVolume also has methods that set values, such as this method to set the fan efficiency when given a number (double).

    /** Sets the value of the FanEfficiency field. **/
    void setFanEfficiency(double value);

### 3.2 ObjectName.cpp
ObjectName.cpp is where the methods declared in the other files are actually written. For example, here is how setFanEfficiency is defined in FanConstantVolume.cpp:

    void FanConstantVolume::setFanEfficiency(double val)
    {
      getImpl<detail::FanConstantVolume_Impl>()->setFanEfficiency(val);
    }

Since FanConstantVolume is the wrapper object, it calls a method of the impl object that is defined as:

    void FanConstantVolume_Impl::setFanEfficiency(double val)
    {
      this->setDouble(OS_Fan_ConstantVolumeFields::FanEfficiency,val);
    }

 