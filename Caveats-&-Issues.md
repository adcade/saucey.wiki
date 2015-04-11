#Caveats
1. To use the `local_safari` profile, in other words to test against a local version of Safari, go to:

	vendor/saucey/drivers/
	
2. And install the `safari_extension.cer`
3. Go `Safari`>`Preferences` and make sure it is enabled.

##Selenium Issues
The issues listed below are some known issues with the Selenium WebDriver.

1. Firefox ≤36.0.3 does not render ANY web driver functions from selenium, fixed in v36.0.4 with selenium 
2. Most of the major web driver functionality, i.e. pressing buttons, following links are completely non-functional for the Safari Web Driver.
3. Locally, some step functionality is non-functional: `iMoveBackwardOnePage`, `iMoveForwardOnePage`,`iRefreshThePage`

##Saucey Issues
1. ~~API functionality is not implemented currently because of  aug blocking functionality.~~
2. ~~Using the current HTML output generator, there is no shell output when running `./saucey`~~
3. Dynamic reporting of error types. Steps that failed are shown, but the output is generic.
4. ~~Duplicate context and usage of FeatureContext~~

##TODO

[ ~~Done~~ / *In Progress* ]

###base tasks
1. ~~Contextualize shell functionality for reusability~~
2. ~~Change FeatureContext to WebContext of its' own.~~
3. *Make context for clicking XY coordinates*
4. *Make context for dragging and dropping with XY coordinates*
5. Load test automation with JMeter API
6. Connect to its own Jenkins CI instance
7. Dockerize!!!

###readme tasks
1. *How to write functional Gherkin tests*
2. How to write custom step definitions
3. How to add saucey to a project
4. How to add/modify yaml and composer dependancies
5. ~~Refactor and add comments to all step definitions~~

###frontend tasks
1. *get.saucey.io*
2. app.saucey.io, finish UI/UX and app skeleton
