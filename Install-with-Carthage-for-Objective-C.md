1. In your Cartfile add Cucumberish

    ```
    github "Ahmed-Ali/Cucumberish"
    ```
2. Run carthage update and add Cucumberish.framework to your test target
3. Go to your test target build phases, and add a new Copy Files phase and set it like the screenshot
![Cucumberish framework in Copy Files phase](https://cloud.githubusercontent.com/assets/5157350/20651317/5e0876ac-b4e3-11e6-8ecf-b3d7099a1a3c.png)

3. Go to your test target build settings, and add the following preprocessor macro:

    ```
    SRC_ROOT=@\"$(SRCROOT)\"
    ``` 
4. Go to your test target folder and create a subfolder. Let's call it **Features**.
5. Add this folder to your test target in Xcode and choose *Create folder references*.
![Features Folder as Folder not a Group](https://cloud.githubusercontent.com/assets/5157350/12533357/f7a94448-c22d-11e5-904a-1c353a76d604.png)
Inside this folder, you will create the .feature files which will contain your test features and scenarios.

6. In your test target project navigator, replace the content of the auto-created test case file with the following:

    ```Objective-C

            #import <Cucumberish/Cucumberish.h>
            __attribute__((constructor))
            void CucumberishInit()
            {
                //Define your step implememntations (the example project contains set of basic implementations using KIF)
                Given(@"it is home screen", ^void(NSArray *args, id userInfo) {
                    //Step implementation code goes here
                });
                And(@"all data cleared", ^void(NSArray *args, id userInfo) {
                    //Step implementation code goes here
                });
                //Optional step, see the comment on this property for more information
                [Cucumberish instance].fixMissingLastScenario = YES;

                //This step is important to help Cucumberish locate your feature files correctly when reporting test failures.
                [Cucumberish instance].testTargetSrcRoot = SRC_ROOT;
                //Tell Cucumberish the name of your features folder, and which bundle contains this directory. And Cucumberish will handle the rest...
                //The ClassThatLocatedInTheRootTestTargetFolder could be any class that exist side by side with your Features folder.
                //So if ClassThatLocatedInTheRootTestTargetFolder exist in the directory YourProject/YourTestTarget
                //Then in our example your .feature files are expected to be in the directory YourProject/YourTestTarget/Features
                NSBundle * bundle = [NSBundle bundleForClass:[ClassThatLocatedInTheRootTestTargetFolder class]];
		
                //Finally, let the magic begin!
                [Cucumberish executeFeaturesInDirectory:@"Features" fromBundle:bundle includeTags:nil excludeTags:nil];
            }
    ```

7. Only in case the name of folder that contains your test target files is different than the test target name, set the value of the Cucumberish property testTargetFolderName to the correct folder name before calling the execute method.

That's it!