The following information & step definitions are available by running: `vendor/bin/behat -di` or `vendor/bin/behat -dl` from the root of the repository.

##Available hooks & definitions

	web | Given /^I wait for (\d+) seconds$/
	    | at `FeatureContext::iWaitForSeconds()`
	
	web | Given /^I set browser window size to "([^"]*)" x "([^"]*)"$/
	    | at `FeatureContext::iSetBrowserWindowSizeToX()`
	
	web | When /^I hover over the element "([^"]*)"$/
	    | at `FeatureContext::iHoverOverTheElement()`
	
	web | When /^I confirm the popup$/
	    | at `FeatureContext::confirmPopup()`
	
	web | When /^(?:|I )cancel the popup$/
	    | at `FeatureContext::cancelPopup()`
	
	web | When /^I should see "([^"]*)" in popup$/
	    | at `FeatureContext::assertPopupMessage()`
	
	web | When /^(?:|I )fill "([^"]*)" in popup$/
	    | at `FeatureContext::setPopupText()`
	
	web | Given /^I click on the element with xpath "([^"]*)"$/
	    | at `FeatureContext::iClickOnTheElementWithXpath2()`
	
	web | When /^I click on the element with xpath \'([^\']*)\'$/
	    | at `FeatureContext::iClickOnTheElementWithXPath()`
	
	web | Given /^I click "([^"]*)"/
	    | at `FeatureContext::iClick()`
	
	web | Given /^I scroll to the bottom$/
	    | at `FeatureContext::iScrollToBottom()`
	
	web | Given /^I scroll to the top$/
	    | at `FeatureContext::iScrollToTop()`
	
	web | Given /^I scroll to the "([^"]*)" (field|link|button)$/
	    | Scroll to a certain element by label.
	    | Requires an "id" attribute to uniquely identify the element in the document.
	    | Example: Given I scroll to the "Submit" button
	    | Example: Given I scroll to the "My Date" field
	    | at `FeatureContext::iScrollToField()`
	
	web | Given /^I am on a new session$/
	    | at `FeatureContext::iAmOnANewSession()`
	
	web | When /^I click ad coordinates$/
	    | at `FeatureContext::iClickAdCoordinates()`
	
	web | Given /^(?:|I )am on (?:|the )homepage$/
	    | Opens homepage.
	    | at `FeatureContext::iAmOnHomepage()`
	
	web | When /^(?:|I )go to (?:|the )homepage$/
	    | Opens homepage.
	    | at `FeatureContext::iAmOnHomepage()`
	
	web | Given /^(?:|I )am on "(?P<page>[^"]+)"$/
	    | Opens specified page.
	    | at `FeatureContext::visit()`
	
	web | When /^(?:|I )go to "(?P<page>[^"]+)"$/
	    | Opens specified page.
	    | at `FeatureContext::visit()`
	
	web | When /^(?:|I )reload the page$/
	    | Reloads current page.
	    | at `FeatureContext::reload()`
	
	web | When /^(?:|I )move backward one page$/
	    | Moves backward one page in history.
	    | at `FeatureContext::back()`
	
	web | When /^(?:|I )move forward one page$/
	    | Moves forward one page in history
	    | at `FeatureContext::forward()`
	
	web | When /^(?:|I )press "(?P<button>(?:[^"]|\\")*)"$/
	    | Presses button with specified id|name|title|alt|value.
	    | at `FeatureContext::pressButton()`
	
	web | When /^(?:|I )follow "(?P<link>(?:[^"]|\\")*)"$/
	    | Clicks link with specified id|title|alt|text.
	    | at `FeatureContext::clickLink()`
	
	web | When /^(?:|I )fill in "(?P<field>(?:[^"]|\\")*)" with "(?P<value>(?:[^"]|\\")*)"$/
	    | Fills in form field with specified id|name|label|value.
	    | at `FeatureContext::fillField()`
	
	web | When /^(?:|I )fill in "(?P<field>(?:[^"]|\\")*)" with:$/
	    | Fills in form field with specified id|name|label|value.
	    | at `FeatureContext::fillField()`
	
	web | When /^(?:|I )fill in "(?P<value>(?:[^"]|\\")*)" for "(?P<field>(?:[^"]|\\")*)"$/
	    | Fills in form field with specified id|name|label|value.
	    | at `FeatureContext::fillField()`
	
	web | When /^(?:|I )fill in the following:$/
	    | Fills in form fields with provided table.
	    | at `FeatureContext::fillFields()`
	
	web | When /^(?:|I )select "(?P<option>(?:[^"]|\\")*)" from "(?P<select>(?:[^"]|\\")*)"$/
	    | Selects option in select field with specified id|name|label|value.
	    | at `FeatureContext::selectOption()`
	
	web | When /^(?:|I )additionally select "(?P<option>(?:[^"]|\\")*)" from "(?P<select>(?:[^"]|\\")*)"$/
	    | Selects additional option in select field with specified id|name|label|value.
	    | at `FeatureContext::additionallySelectOption()`
	
	web | When /^(?:|I )check "(?P<option>(?:[^"]|\\")*)"$/
	    | Checks checkbox with specified id|name|label|value.
	    | at `FeatureContext::checkOption()`
	
	web | When /^(?:|I )uncheck "(?P<option>(?:[^"]|\\")*)"$/
	    | Unchecks checkbox with specified id|name|label|value.
	    | at `FeatureContext::uncheckOption()`
	
	web | When /^(?:|I )attach the file "(?P<path>[^"]*)" to "(?P<field>(?:[^"]|\\")*)"$/
	    | Attaches file to field with specified id|name|label|value.
	    | at `FeatureContext::attachFileToField()`
	
	web | Then /^(?:|I )should be on "(?P<page>[^"]+)"$/
	    | Checks, that current page PATH is equal to specified.
	    | at `FeatureContext::assertPageAddress()`
	
	web | Then /^(?:|I )should be on (?:|the )homepage$/
	    | Checks, that current page is the homepage.
	    | at `FeatureContext::assertHomepage()`
	
	web | Then /^the (?i)url(?-i) should match (?P<pattern>"(?:[^"]|\\")*")$/
	    | Checks, that current page PATH matches regular expression.
	    | at `FeatureContext::assertUrlRegExp()`
	
	web | Then /^the response status code should be (?P<code>\d+)$/
	    | Checks, that current page response status is equal to specified.
	    | at `FeatureContext::assertResponseStatus()`
	
	web | Then /^the response status code should not be (?P<code>\d+)$/
	    | Checks, that current page response status is not equal to specified.
	    | at `FeatureContext::assertResponseStatusIsNot()`
	
	web | Then /^(?:|I )should see "(?P<text>(?:[^"]|\\")*)"$/
	    | Checks, that page contains specified text.
	    | at `FeatureContext::assertPageContainsText()`
	
	web | Then /^(?:|I )should not see "(?P<text>(?:[^"]|\\")*)"$/
	    | Checks, that page doesn't contain specified text.
	    | at `FeatureContext::assertPageNotContainsText()`
	
	web | Then /^(?:|I )should see text matching (?P<pattern>"(?:[^"]|\\")*")$/
	    | Checks, that page contains text matching specified pattern.
	    | at `FeatureContext::assertPageMatchesText()`
	
	web | Then /^(?:|I )should not see text matching (?P<pattern>"(?:[^"]|\\")*")$/
	    | Checks, that page doesn't contain text matching specified pattern.
	    | at `FeatureContext::assertPageNotMatchesText()`
	
	web | Then /^the response should contain "(?P<text>(?:[^"]|\\")*)"$/
	    | Checks, that HTML response contains specified string.
	    | at `FeatureContext::assertResponseContains()`
	
	web | Then /^the response should not contain "(?P<text>(?:[^"]|\\")*)"$/
	    | Checks, that HTML response doesn't contain specified string.
	    | at `FeatureContext::assertResponseNotContains()`
	
	web | Then /^(?:|I )should see "(?P<text>(?:[^"]|\\")*)" in the "(?P<element>[^"]*)" element$/
	    | Checks, that element with specified CSS contains specified text.
	    | at `FeatureContext::assertElementContainsText()`
	
	web | Then /^(?:|I )should not see "(?P<text>(?:[^"]|\\")*)" in the "(?P<element>[^"]*)" element$/
	    | Checks, that element with specified CSS doesn't contain specified text.
	    | at `FeatureContext::assertElementNotContainsText()`
	
	web | Then /^the "(?P<element>[^"]*)" element should contain "(?P<value>(?:[^"]|\\")*)"$/
	    | Checks, that element with specified CSS contains specified HTML.
	    | at `FeatureContext::assertElementContains()`
	
	web | Then /^the "(?P<element>[^"]*)" element should not contain "(?P<value>(?:[^"]|\\")*)"$/
	    | Checks, that element with specified CSS doesn't contain specified HTML.
	    | at `FeatureContext::assertElementNotContains()`
	
	web | Then /^(?:|I )should see an? "(?P<element>[^"]*)" element$/
	    | Checks, that element with specified CSS exists on page.
	    | at `FeatureContext::assertElementOnPage()`
	
	web | Then /^(?:|I )should not see an? "(?P<element>[^"]*)" element$/
	    | Checks, that element with specified CSS doesn't exist on page.
	    | at `FeatureContext::assertElementNotOnPage()`
	
	web | Then /^the "(?P<field>(?:[^"]|\\")*)" field should contain "(?P<value>(?:[^"]|\\")*)"$/
	    | Checks, that form field with specified id|name|label|value has specified value.
	    | at `FeatureContext::assertFieldContains()`
	
	web | Then /^the "(?P<field>(?:[^"]|\\")*)" field should not contain "(?P<value>(?:[^"]|\\")*)"$/
	    | Checks, that form field with specified id|name|label|value doesn't have specified value.
	    | at `FeatureContext::assertFieldNotContains()`
	
	web | Then /^the "(?P<checkbox>(?:[^"]|\\")*)" checkbox should be checked$/
	    | Checks, that checkbox with specified in|name|label|value is checked.
	    | at `FeatureContext::assertCheckboxChecked()`
	
	web | Then /^the checkbox "(?P<checkbox>(?:[^"]|\\")*)" (?:is|should be) checked$/
	    | Checks, that checkbox with specified in|name|label|value is checked.
	    | at `FeatureContext::assertCheckboxChecked()`
	
	web | Then /^the "(?P<checkbox>(?:[^"]|\\")*)" checkbox should not be checked$/
	    | Checks, that checkbox with specified in|name|label|value is unchecked.
	    | at `FeatureContext::assertCheckboxNotChecked()`
	
	web | Then /^the checkbox "(?P<checkbox>(?:[^"]|\\")*)" should (?:be unchecked|not be checked)$/
	    | Checks, that checkbox with specified in|name|label|value is unchecked.
	    | at `FeatureContext::assertCheckboxNotChecked()`
	
	web | Then /^the checkbox "(?P<checkbox>(?:[^"]|\\")*)" is (?:unchecked|not checked)$/
	    | Checks, that checkbox with specified in|name|label|value is unchecked.
	    | at `FeatureContext::assertCheckboxNotChecked()`
	
	web | Then /^(?:|I )should see (?P<num>\d+) "(?P<element>[^"]*)" elements?$/
	    | Checks, that (?P<num>\d+) CSS elements exist on the page
	    | at `FeatureContext::assertNumElements()`
	
	web | Then /^print current URL$/
	    | Prints current URL to console.
	    | at `FeatureContext::printCurrentUrl()`
	
	web | Then /^print last response$/
	    | Prints last response to console.
	    | at `FeatureContext::printLastResponse()`
	
	web | Then /^show last response$/
	    | Opens last response content in browser.
	    | at `FeatureContext::showLastResponse()`
	
	shell | Given I am in :dir directory
	      | Changes directory to :directory requested.
	      | Example: Given I am in "/Users/bWayne/secretfiles/batman"
	      | Example: And I am in "/Users/bWayne/secretfiles/batman"
	      | at `ShellContext::iAmInDirectory()`
	
	shell | When /^I run "([^"]*)"$/
	      | Runs a command line argument.
	      | Example: When I run ".openCaveEntrance"
	      | Example: And I run ".openCaveEntrance"
	      | at `ShellContext::iRun()`
	
	shell | Then I should see:
	      | Asserts against previously run command line argument.
	      | Example: Then I should see:
	      |          """
	      |          Opening cave, master Bruce.
	      |          """
	      | Example: And I should see:
	      |          """
	      |          Opening cave, master Bruce.
	      |          """
	      | at `ShellContext::iShouldSee()`
	
	api | Given /^I am authenticating as "([^"]*)" with "([^"]*)" password$/
	    | Adds Basic Authentication header to next request.
	    | Example: And I am authenticating as "bruceWayne" with "iLoveBats123"
	    | Example: Given I am authenticating as "bruceWayne" with "iLoveBats123"
	    | at `APIContext::iAmAuthenticatingAs()`
	
	api | Given /^I set header "([^"]*)" with value "([^"]*)"$/
	    | Sets a HTTP Header.
	    | Example: And I set header "username" with "notBatman"
	    | Example: Given I set header "username" with "notBatman"
	    | at `APIContext::iSetHeaderWithValue()`
	
	api | When /^(?:I )?send a ([A-Z]+) request to "([^"]+)"$/
	    | Sends HTTP request to specific relative URL.
	    | Example: And I send a GET request to "/heroes/list"
	    | Example: Given I send a GET request to "/heroes/list"
	    | at `APIContext::iSendARequest()`
	
	api | When /^(?:I )?send a ([A-Z]+) request to "([^"]+)" with values:$/
	    | Sends HTTP request to specific URL with field values from Table.
	    | Example: And I send a GET request to "/heroes/list" with values:
	    |              | userId | 27 |
	    |              | username | bruceWayne |
	    |              | password | iLoveBats123 |
	    | Example: When I send a GET request to "/heroes/list" with values:
	    |              | userId | 27 |
	    |              | username | bruceWayne |
	    |              | password | iLoveBats123 |
	    | at `APIContext::iSendARequestWithValues()`
	
	api | When /^(?:I )?send a ([A-Z]+) request to "([^"]+)" with body:$/
	    | Sends HTTP request to specific URL with raw body from PyString.
	    | Example: And I send a GET request to "/heroes/list" with body:
	    |          """
	    |          [
	    |             {
	    |               "body": "I am not batman I take serious offense to any claims suggesting such outlandish remarks.",
	    |                "id" : 1
	    |             }
	    |          ]
	    |          """
	    | Example: When I send a GET request to "/heroes/list" with body:
	    |          """
	    |          [
	    |             {
	    |               "body": "I am not batman I take serious offense to any claims suggesting such outlandish remarks.",
	    |                "id" : 1
	    |             }
	    |          ]
	    |          """
	    | at `APIContext::iSendARequestWithBody()`
	
	api | When /^(?:I )?send a ([A-Z]+) request to "([^"]+)" with form data:$/
	    | Sends HTTP request to specific URL with form data from PyString.
	    | Example: And I send a POST request to "/heroes/list" with form data:
	    |          """
	    |          [
	    |             {
	    |               "postId": 1,
	    |               "id": 1,
	    |               "name": "I know who Batman is",
	    |               "email": "Eliseo@gardner.biz",
	    |             }
	    |          ]
	    |          """
	    | Example: When I send a POST request to "/heroes/list" with form data:
	    |          """
	    |          [
	    |             {
	    |               "postId": 1,
	    |               "id": 1,
	    |               "name": "I know who Batman is",
	    |               "email": "Eliseo@gardner.biz",
	    |             }
	    |          ]
	    |          """
	    | at `APIContext::iSendARequestWithFormData()`
	
	api | Then /^(?:the )?response code should be (\d+)$/
	    | Checks that response has specific status code.
	    | Example: And the response code should be 503
	    | Example: Then the response code should be 200
	    | at `APIContext::theResponseCodeShouldBe()`
	
	api | Then /^(?:the )?response should contain "([^"]*)"$/
	    | Checks that response body contains specific text.
	    | Example: And the response should contain "Bruce Wayne cannot be Batman."
	    | Example: Then the response should contain "Bruce Wayne cannot be Batman."
	    | at `APIContext::theResponseShouldContain()`
	
	api | Then /^(?:the )?response should not contain "([^"]*)"$/
	    | Checks that response body doesn't contains specific text.
	    | Example: And the response should not contain "Bruce Wayne is Batman."
	    | Example: Then the response should not contain "Bruce Wayne is Batman."
	    | at `APIContext::theResponseShouldNotContain()`
	
	api | Then /^(?:the )?response should contain json:$/
	    | Checks that response body contains JSON from PyString.
	    | Example: And the response should contain json:
	    |          """
	    |          [
	    |             {
	    |               "postId": 1,
	    |               "id": 1,
	    |               "name": "I know who Batman is",
	    |               "email": "Eliseo@gardner.biz",
	    |             }
	    |          ]
	    |          """
	    | Example: Then the response should contain json:
	    |          """
	    |          [
	    |             {
	    |               "postId": 1,
	    |               "id": 1,
	    |               "name": "I know who Batman is",
	    |               "email": "Eliseo@gardner.biz",
	    |             }
	    |          ]
	    |          """
	    | at `APIContext::theResponseShouldContainJson()`
	
	api | Then print response
	    | Prints last response body.
	    | Example: Then print response
	    | at `APIContext::printResponse()`
	
	api | Given /^I authenticated as "(\S+)"$/
	    | Calls specified command
	    | Example: When I authenicated as "bruceWayne"
	    | Example: Given I authenicated as "bruceWayne"
	    | at `APIContext::iAuthenticateAs()`
	
	api | When /^I authenticate as "(\S+)"$/
	    | Calls specified command
	    | Example: When I authenicated as "bruceWayne"
	    | Example: Given I authenicated as "bruceWayne"
	    | at `APIContext::iAuthenticateAs()`
	
	api | Given /^I called "(\S+)"$/
	    | Calls specified command
	    | Example: When I called "heroes/list"
	    | Example: Given I called "heroes/list"
	    | at `APIContext::iCallCommand()`
	
	api | When /^I call "(\S+)"$/
	    | Calls specified command
	    | Example: When I called "heroes/list"
	    | Example: Given I called "heroes/list"
	    | at `APIContext::iCallCommand()`
	
	api | Given /^I called "(\S+)" with the following body text:$/
	    | Calls specified command with text
	    | Example: Given I called "/heroes/list" with the following body text:
	    |          """
	    |          [
	    |             {
	    |               "body": "I am not batman I take serious offense to any claims suggesting such outlandish remarks.",
	    |                "id" : 1
	    |             }
	    |          ]
	    |          """
	    | Example: When I called "/heroes/list" with the following body text:
	    |          """
	    |          [
	    |             {
	    |               "body": "I am not batman I take serious offense to any claims suggesting such outlandish remarks.",
	    |                "id" : 1
	    |             }
	    |          ]
	    |          """
	    | at `APIContext::iCallCommandWithBodyText()`
	
	api | When /^I call "(\S+)" with the following body text:$/
	    | Calls specified command with text
	    | Example: Given I called "/heroes/list" with the following body text:
	    |          """
	    |          [
	    |             {
	    |               "body": "I am not batman I take serious offense to any claims suggesting such outlandish remarks.",
	    |                "id" : 1
	    |             }
	    |          ]
	    |          """
	    | Example: When I called "/heroes/list" with the following body text:
	    |          """
	    |          [
	    |             {
	    |               "body": "I am not batman I take serious offense to any claims suggesting such outlandish remarks.",
	    |                "id" : 1
	    |             }
	    |          ]
	    |          """
	    | at `APIContext::iCallCommandWithBodyText()`
	
	api | Given /^I called "(\S+)" with the following value(s?):$/
	    | Calls specified command with fields
	    | Example: Given I called "/heroes/list" with the following values:
	    |              | userId | 27 |
	    |              | username | bruceWayne |
	    |              | password | iLoveBats123 |
	    | Example: When I called "/heroes/list" with the following values:
	    |              | userId | 27 |
	    |              | username | bruceWayne |
	    |              | password | iLoveBats123 |
	    | at `APIContext::iCallCommandWithValue()`
	
	api | When /^I call "(\S+)" with the following value(s?):$/
	    | Calls specified command with fields
	    | Example: Given I called "/heroes/list" with the following values:
	    |              | userId | 27 |
	    |              | username | bruceWayne |
	    |              | password | iLoveBats123 |
	    | Example: When I called "/heroes/list" with the following values:
	    |              | userId | 27 |
	    |              | username | bruceWayne |
	    |              | password | iLoveBats123 |
	    | at `APIContext::iCallCommandWithValue()`
	
	api | Given /^I called "(\S+)" with the following value(s?) from JSON:$/
	    | Calls specified command with fields
	    | Example: Given I called "/heroes/list" with the following values from JSON:
	    |          """
	    |          [
	    |             {
	    |               "postId": 1,
	    |               "id": 1,
	    |               "name": "I know who Batman is",
	    |               "email": "Eliseo@gardner.biz",
	    |             }
	    |          ]
	    |          """
	    | Example: When I called "/heroes/list" with the following values from JSON:
	    |          """
	    |          [
	    |             {
	    |               "postId": 1,
	    |               "id": 1,
	    |               "name": "I know who Batman is",
	    |               "email": "Eliseo@gardner.biz",
	    |             }
	    |          ]
	    |          """
	    | at `APIContext::iCallCommandWithValueFromJSON()`
	
	api | When /^I call "(\S+)" with the following value(s?) from JSON:$/
	    | Calls specified command with fields
	    | Example: Given I called "/heroes/list" with the following values from JSON:
	    |          """
	    |          [
	    |             {
	    |               "postId": 1,
	    |               "id": 1,
	    |               "name": "I know who Batman is",
	    |               "email": "Eliseo@gardner.biz",
	    |             }
	    |          ]
	    |          """
	    | Example: When I called "/heroes/list" with the following values from JSON:
	    |          """
	    |          [
	    |             {
	    |               "postId": 1,
	    |               "id": 1,
	    |               "name": "I know who Batman is",
	    |               "email": "Eliseo@gardner.biz",
	    |             }
	    |          ]
	    |          """
	    | at `APIContext::iCallCommandWithValueFromJSON()`
	
	api | Then I get a response with a status code of :code
	    | Example: And I get a response with a status code of 503
	    | Example: Then I get a response with a status code of 503
	    | at `APIContext::iGetAResponseWithAStatusCodeOf()`
	
	api | Then I get a successful response
	    | Example: And I get successful response
	    | Example: Then I get successful response
	    | at `APIContext::iGetASuccessfulResponse()`
	
	api | Then I get an unsuccessful response with a status code of :code
	    | Example: And I get unsuccessful response with a status code of 503
	    | Example: Then I get unsuccessful response with a status code of 404
	    | at `APIContext::iGetAnUnsuccessfulResponseWithAStatusCodeOf()`
	
	api | Then the response contains the following value(s):
	    | Example: Then the response contains the following values:
	    |              | userId | 27 |
	    |              | username | bruceWayne |
	    |              | postId | 2 |
	    | Example: And the response contains the following value:
	    |              | userId | 27 |
	    | at `APIContext::theResponseContainsTheFollowingValue()`
	
	api | Then the response contains :count resource(s) with the following data:
	    | Example: Then the response contains 3 resources with the following values:
	    |              | userId | 27 |
	    |              | username | bruceWayne |
	    |              | postId | 2 |
	    | Example: And the response contains 1 resource with the following value:
	    |              | userId | 27 |
	    | at `APIContext::theResponseContainsResourceWithTheFollowingData()`
	
	api | Then /^the response is stored as "(\S+)"$/
	    | Example: Then the response is stored as "heroes/list/users/batman"
	    | Example: And the response is stored as "heroes/list/users/batman"
	    | at `APIContext::theResponseIsStored()`

Thanks to [@everzet](https://github.com/everzet)!
