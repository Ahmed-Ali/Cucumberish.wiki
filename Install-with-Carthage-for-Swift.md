1. In your Cartfile add Cucumberish

    ```
    github "Ahmed-Ali/Cucumberish"
    ```
2. Run 'carthage update' and add Cucumberish.framework to your test target
3. Go to your test target build phases, and add a new Copy Files phase and set it like the screenshot
![Cucumberish framework in Copy Files phase](https://cloud.githubusercontent.com/assets/5157350/20651317/5e0876ac-b4e3-11e6-8ecf-b3d7099a1a3c.png)
4. Go to your test target build settings, and add the following preprocessor macro:

    ```
    SRC_ROOT=@\"$(SRCROOT)\"
    ```
   
5. Go to your test target folder and create a subfolder. Let's call it **Features**.
6. Add this folder to your test target in Xcode and choose *Create folder references*.
![Features Folder as Folder not a Group](https://cloud.githubusercontent.com/assets/5157350/12533357/f7a94448-c22d-11e5-904a-1c353a76d604.png)
Inside this folder, you will create the .feature files which will contain your test features and scenarios.

7. Replace the content of the auto-created test case file with the following:

    ```Swift
            import Foundation
            import Cucumberish
            class CucumberishInitializer: NSObject {
                class func CucumberishSwiftInit()
                {
                    //Using XCUIApplication only available in XCUI test targets not the normal Unit test targets.
                    var application : XCUIApplication!
                    //A closure that will be executed only before executing any of your features
                    beforeStart { () -> Void in
                        //Any global initialization can go here
                    }
                    //A Given step definition
                    Given("the app is running") { (args, userInfo) -> Void in
                        
                    }
                    //Another step definition
                    And("all data cleared") { (args, userInfo) -> Void in
                        //Assume you defined an "I tap on \"(.*)\" button" step previousely, you can call it from your code as well.
                        let testCase = userInfo?[kXCTestCaseKey] as? XCTestCase
                        SStep(testCase, "I tap the \"Clear All Data\" button")
                    }
                    //Create a bundle for the folder that contains your "Features" folder. In this example, the CucumberishInitializer.swift file is in the same directory as the "Features" folder.
                    let bundle = Bundle(for: CucumberishInitializer.self)

                    Cucumberish.executeFeatures(inDirectory: "Features", from: bundle, includeTags: nil, excludeTags: nil)
                }
            }
    ```

6. Create a new Objective-C .m file
7. Replace the contents of this file with the following:
            
    ```Objective-C
            //Replace CucumberishExampleUITests with the name of your swift test target
            #import "CucumberishExampleUITests-Swift.h"
            __attribute__((constructor))
            void CucumberishInit()
            {
                [Cucumberish instance].testTargetSrcRoot = SRC_ROOT;
                [CucumberishInitializer CucumberishSwiftInit];
            }
    ```

8. Only in case the name of folder that contains your test target files is different than the test target name, set the value of the Cucumberish property testTargetFolderName to the correct folder name before calling the execute method.

And you are ready to get started!