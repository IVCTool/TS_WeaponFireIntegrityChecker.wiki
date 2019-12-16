# How to Build

First, follow the instructions to install the [IVCT Framework](https://github.com/MSG134/IVCT_Framework) if it is not already done. Make sure the compiled files are present on the local m2 repository as this project is dependent on them.

gradlew clean  
gradlew build  
gradlew install

The same steps then need to be performed for the Models & Encoders project, available at https://github.com/MSG134/Models-Encoders

When these dependencies are taken care of, you must then setup the Pitch dependencies for the WeaponFireIntegrityChecker and its agent.

Make sure the WeaponFireAgent/WeaponFireAgent.gradle and TS_WeaponFireIntegrityChecker/TS_WeaponFireIntegrityChecker.gradle "compileOnly files" and "runtime fileTree" values point to your installation of pRTI (or other RTI) by removing the IEEE1516e dependencies:
![Remove](https://github.com/IVCTool/models-encoders/blob/master/removeLine.png) 
and replacing them with Pitch dependencies: 
![Add](https://github.com/IVCTool/models-encoders/blob/master/image.png) 

 - It is important to copy and paste the TS/IVCT_Runtime contents to the IVCT_Framework/RuntimeConfig folder without overwriting.
 - Copy also the contents of TS\_WeaponFireIntegrityChecker/build/install/TS\_WeaponFireIntegrityChecker/ folder IVCT\_Framework\_RuntimeConfig/TestSuites/
 - Then set the rtiHostName in IVCT’s RuntimeConfig/WeaponFireAgent/TS_WeaponFireIntegrityChecker/TcParam.json
 - If you are using the SiSuT (Agent), then its RuntimeConfig/IVCTsut/WeaponFireAgent/resources/config/config.properties must be set with proper values.

The badge and the SuT information should have been copied from the TestSuite to the IVCT_Framework'S RuntimeConfig.