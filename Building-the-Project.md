# How to Build

First, follow the instructions to install the [IVCT Framework](https://github.com/MSG134/IVCT_Framework) if it is not already done. Make sure the compiled files are present on the local m2 repository as this project is dependent on them.

./gradlew clean  
./gradlew build  
./gradlew install

The same steps then need to be performed for the Model & Encoders project, available at https://github.com/MSG134/Models-Encoders

It is important to copy and paste some files to the IVCT\_Framework RuntimeConfig folder.
 -The contents of TS\_WeaponFireIntegrityChecker/build/install/TS\_WeaponFireIntegrityChecker/ folder need to be copied into IVCT\_Framework\_RuntimeConfig/TestSuites/
 - if you modified any element in the WeaponFireAgent/src/main/resources/ folder, copy them into RuntimeConfig/IVCTsut/WeaponFireAgent/resources/

The badge and the SuT information should have been copied from the TestSuite to the IVCT_Framework'S RuntimeConfig.