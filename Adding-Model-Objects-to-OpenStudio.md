> [Wiki](Home) ▸ **Adding Model Objects to OpenStudio**

### Contents
1. [Design Your Work](#1-design-your-work)
2. [Editing the OpenStudio IDD](#2-editing-the-openstudio-idd)
3. [Model Object Source Code Files](#3-model-object-source-code-files)
    1. [Header Files](#31-header-files)
    2. [Source File](#32-source-file)
    3. [Generating Source Code Files as a Starting Point](#33-generating-source-code-files-as-a-starting-point)
    4. [Making Your Object Available to the Rest of OpenStudio](#34-making-your-object-available-to-the-rest-of-openstudio)

## 1. Design Your Work
The first step in adding a new model object to OpenStudio is to think about what the object will do.  Think about why the object is being added, what OpenStudio user interfaces the object can be accessed from, what other objects the new object will have to interact with, and what special functionalities or operations will the new object need.  The whole purpose of the OpenStudio object model is to provide intelligent access to the OpenStudio model - this step is where we need to think about what intelligence this new object needs.  A design document should be developed which describes what fields the new object will have, what special methods it will have, and how the user will interact with the object in the OpenStudio user interfaces.  This document does not have to be very formal or in depth, a member of the OpenStudio team can help to review and refine this design.  Only after thinking through the initial design should you proceed to the next steps which implement that design.

## 2. Editing the OpenStudio IDD 
EnergyPlus uses an .idd file that describes the fields that each object has, what can go in those fields, and provides defaults.  OpenStudio also has an .idd file that serves the same purpose; however, the EnergyPlus and OpenStudio .idd files aren't the same.  Thinking through what fields each object has (e.g. the data that is saved in an OSM file) is an important part of the design of a new OpenStudio object.  In many cases the new OpenStudio object will have very similar fields to an EnergyPlus object.  However, there are also cases where the OpenStudio object does not need certain fields, needs additional fields, or the object does not correspond to an EnergyPlus object at all!  Thinking about these concerns in the design is very important because if the fields of an OpenStudio object change the model object will need to be changed and code will have to be implemented to version translate old versions of the object to the new version.
Once the object design is complete and all the fields are known, we can add a definition of the new object to the OpenStudio.idd file.  Depending on how similar the object is to an existing EnergyPlus object it may be useful to copy the IDD entry for the EnergyPlus object to use as a starting point for the OpenStudio IDD object.
 
The OpenStudio.idd can be found at:

    openstudiocore\resources\model\OpenStudio.idd

Some particular notes:

* OpenStudio IDD objects are prefixed with OS: 
* OpenStudio IDD objects have a **handle** field as the first field, you can copy this from another OpenStudio IDD object to the top of the new IDD object:

        A1, \field Handle
            \type handle
            \required-field

* If you used an existing EnergyPlus IDD object as a starting point you will have to update field numbers as field indices change (e.g. to add the handle field)
* OpenStudio tracks node names so you must add the "\reference ConnectionObject" to the name field of HVAC components and "\object-list ConnectionNames" to nodes. This field in the EnergyPlus idd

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

### 3.2 Source File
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

### 3.3 Generating Source Code Files as a Starting Point

The files that are needed to describe a model object can be written by hand.  However, there is a script that can be used to generate files as a starting point.  These files won’t have all of the functionality that needs to be included, but will start you off of the right path.  The project will need to be built using the latest OpenStudio.idd file before running this script in order to correctly generate classes for your object.

1. Open a command prompt

    cd C:\Projects\OpenStudio_branch\developer\ruby

2. Generate new files using the 'GenerateClass.rb' script

    ruby -I"C:\Projects\OpenStudio_branch\build\OpenStudioCore-prefix\src\OpenStudioCore-build\ruby\Debug" GenerateClass.rb  -s "model" -c "ObjectName" -b "BaseClassName" -o exit
"C:\Projects\OpenStudio_branch\openstudiocore\src\model" -p -q -i "OS:ObjectName""

"C:\Program Files\OpenStudio 1.11.0\ruby-install\ruby\bin\ruby.exe" -I "..\..\build-msvc-x64\OSCore-prefix\src\OSCore-build\ruby\Debug" GenerateClass.rb -s "model" -c "AirflowNetworkMultiZoneSurface" -b "ModelObject" -o "..\..\openstudiocore\src\model" -p -q -i "OS:AirflowNetwork:MultiZoneSurface"

c:\Users\jdegraw\Projects\OpenStudio\developer\ruby>c:\Users\jdegraw\Projects\OpenStudio\build-msvc-x64\Ruby-prefix\src\Ruby\bin\ruby.exe -I c:\Users\jdegraw\Projects\OpenStudio2016\build-msvc-x64\OSCore-prefix\src\OSCore-build\ruby\Debug GenerateClass.rb -s "model" -c "AirflowNetworkMultiZoneSurface" -b "ModelObject" -o "..\..\openstudiocore\src\model" -p -q -i "OS:AirflowNetwork:MultiZoneSurface"

3. Paste second command above, replacing ObjectName with the actual object name and BaseClassName with the desired base class name.  The OS:ObjectName should match the OpenStudio.idd.  Press Enter.
4. Open:  C:\Projects\OpenStudio_branch\openstudiocore\src\model.  You should see 3 new files for your component.
5. Commit these files to your Branch by Right-Clicking on the files and selecting SVN Add then clicking SVN Commit.  Remember, you’ll need the [#identifier] in the commit message, along with a description of what you are doing.  In this case, something like “adding new files for ObjectName.”


### 3.4 Making Your Object Available to the Rest of OpenStudio
At this point, the rest of OpenStudio doesn't know about the new objects you have added.  In order to tell it about these objects, you need to add references in the following files (model objects are added in alphabetical order):

1. Register constructors in openstudiocore\src\model\Model.cpp – this allows the model to create objects of this type

        REGISTER_CONSTRUCTOR(ObjectName);
        ...
        REGISTER_COPYCONSTRUCTORS(ObjectName);

2. Add includes in openstudiocore\src\model\ConcreteModelObjects.hpp - this provides a list of all model objects

        #include "ObjectName.hpp"
        ...
        #include "ObjectName_Impl.hpp"

3. Add file names to openstudiocore\src\model\CMakeLists.txt - this adds your files to the project build

        ObjectName.hpp
        ObjectName_Impl.hpp
        ObjectName.cpp
        ...
        ObjectName_Impl.hpp

4. Add objects to the SWIG input files - this exports your model object to other languages using SWIG. The exact .i file will vary based on the object you are using. HVAC-related objects go in openstudiocore\src\model\ModelHVAC.i, and so on. There are also slightly different macros to use if your object is unique (i.e. at most one per model).

        MODELOBJECT_TEMPLATES(ObjectName);
        ...
        SWIG_MODELOBJECT(ObjectName);

5. Add schedule-type objects to openstudiocore\src\model\ScheduleTypeRegistry.cpp

        {"ZoneHVACPackagedTerminalAirConditioner","Availability",
         "availabilitySchedule",false,"Availability",0.0,1.0},

Once you have made all of these changes you will need to build the project again (at this stage you can build only the openstudio_model project to save time).  The first time you try to build Visual Studio will detect the change to the CMakeLists.txt file and prompt you to stop the build and reload the project including the new files.  Press No at the prompt to begin building the entire project after reloading.  After the files have been added to the Visual Studio project (they will show up under openstudio_model) you can build the openstudio_model project.

## 4. Testing Your Code
OpenStudio contains thousands of files.  In order to ensure that a change in one file doesn't break something in another file, tests are written for each new addition.  These tests are part of the OpenStudio source code and need to be run on your branch before you is integrated into OpenStudio.

### 4.1 Creating a Test File
The test framework that OpenStudio uses is called gtest. To make a new test:

1. Open:  C:\Projects\OpenStudio_branch\openstudiocore\src\model\test
2. Copy an existing test file to a new file called:  ObjectName_GTest.cpp
3. Open C:\Projects\OpenStudio_branch\openstudiocore\src\model\CMakeLists.txt 
4. and add a reference to ObjectName_GTest.cpp along with the other gtest files.

### 4.2	Writing the Tests
The test file should contain tests for each method in the object, (all setters, getters, etc.) as well as test that it connects and disconnects from a loop, can be removed, etc.  Each test is declared using either the TEST or TEST_F macros and should have a unique name.  The test body is all the code between the curly braces defining the test, this code is run each time the test is invoked.  Within the test body we can create and use model objects and make test assertions.  There are two primary types of assertions we can make.  Assertions starting with ASSERT halt the entire test if the test condition fails while those starting with EXPECT register a failure but allow the test continue. Like the source code, the best way to understand how to write your own tests is to look at and copy tests from similar, existing files.  Also, it is good practice to comment your test code to state what you are trying to test.  This makes code review faster and easier for everyone.

A particularly well-commented example test file can be found at:

    openstudiocore\Openstudiocore\src\model\test\CoilCoolingDXTwoSpeed_GTest.cpp

### 4.3	Running the Tests
Running Tests from Visual Studio
This method assumes you will run the tests with VS rather than at the command line.

1. Open:  OpenStudioCore.sln in VS
2. Right click openstudio_model_tests :   	>   Set As Startup Project
3. Right click openstudio_model_tests:		 >   Properties
Configuration Properties:	 >    Debugging
Command Arguments:	 >    --gtest_filter=*ObjectName*
Working Directory:	C:\OpenStudio\build\OpenStudioCore-prefix\src\OpenStudioCore-build\Products\Debug
4. VS > Play (green triangle at top of main VS screen)
You can insert break points into the source code or the gtest to debug while the tests are running.  This can help you debug if a test is failing.
5. The debug logs will come out as ModelFixtureTest.log at:
C:\OpenStudio\build\OpenStudioCore-prefix\src\OpenStudioCore-build\Products\Debug