#The Cellar
MOAR information & step definitions are available by running: `vendor/bin/behat -di` or `vendor/bin/behat -dl` from the root of the repository.

| indicator | definition |
| --- | --- |
| Given^^^ | `Given`, `When`, `And` are interchangeable |
| Given^^ | `Given`, `And` are interchangeable |
| When^ | `When`, `And` are interchangeable |
| Then^ | `Then`, `And` are interchangeable |
| element^^^ | `field`, `link`, `button` are interchangeable | 
| id^^^ | `id`, `name`, `value` are interchangeable |
| - col1 - col2 - | markdown table with pipe line |
| - col1 - col2 - - col1 - col2 - | markdown table with pipe lines and line breaks |
| context^^^ | `body text`, `value(s)`, `value(s) from JSON` are interchangeable |
| requestType^^^ | `GET`, `PUT`, `DELETE`, `POST`, `OPTIONS` are interchangeable |


##Available hooks & definitions

| type | gherkin step | example | from context |
| --- | --- | --- |
| web | Given^^ I am on "value" | Given I am on "/" | WebContext |
| web | Given^^ I am on homepage | Given I am on homepage | WebContext |
| web | Given^^^ I wait for # seconds | And I wait for 2 seconds | WebContext |
| web | Given^^^ I set browser window size to "#" x "#" | And I set browser window size to "1800" x "1200" | WebContext |
| web | Given^^^ I hover over the element "id" | When I hover over the element "sign-up-button" | WebContext |
| web | Given^^^ I confirm the popup | And I confirm the popup I confirm the popup | WebContext |
| web | When^ I cancel the popup | And I cancel the popup | WebContext |
| web | When^ I should see "string" in popup | And I should see "Hello" in popup | WebContext |
| web | When^ I fill "string" in popup | When I fill "Hey" in popup | WebContext |
| web | Given^^^ I click on the element with xpath "xpath" | And I click on the element with xpath '//*[@id="button""]' | WebContext |
| web | Given^^^ I click "id" | When I click "sign-up-button" | WebContext |
| web | Given^^^ I scroll to the bottom | And I scroll to the top | WebContext |
| web | Given^^^ I scroll to the top | And I scroll to the top | WebContext |
| web | Given^^^ I scroll to the "id" element^^^ | When I scroll to the "sign-up" link | WebContext |
| web | Given I am on a new session | Given I am on a new session | WebContext |
| web | Given^^^ I go to the homepage | And I go to the homepage | WebContext |
| web | And^^ I go to "value" | And^^ I go to "http://google.com" | WebContext |
| web | Given^^^ I reload the page | When I reload the page | WebContext |
| web | Given^^^ I move backward one page | And I move backward one page | WebContext |
| web | Given^^^ I move forward one page | And I move forward one page | WebContext |
| web | Given^^^ I press "id" | And I press "sign-up-button" | WebContext |
| web | Given^^^ I follow "id" | And I follow "sign-up-link" | WebContext |
| web | Given^^^ I fill in "id" with "value" | And I fill in "first-name" with "bruce" | WebContext |
| web | Given^^^ I fill in "value" for "form" | And I fill in "Wayne" for "last-name" | WebContext |
| web | When^  I fill in the following: | When I fill in the following:  - email - bruce.wayne@wayneenterprise.com -  - phone - 555-111-1234 - | WebContext |
| web | When^ I select "option" from "id^^^" | And I select "male" from "gender" | WebContext |
| web | When^ I additionally select "option" from "id^^^" | And I select "male" from "gender" | WebContext |
| web | When^ I check "id^^^" | And I check "entrepreneur" | WebContext |
| web | When^  I uncheck "id^^^" | And I uncheck "hero" | WebContext |
| web | When^ I attach the file "path/to/item" to "id^^^" | When I attach the file "saucey/config/service.json" to "service" | WebContext |
| web | Then^ I should be on homepage | Then I should be on "http://google.com/?q=who+is+batman" | WebContext |
| web | Then^ I should be on "value" | And I should be on homepage | WebContext |
| web | Then^ the url should match "value" | Then the url should match "newyorktimes" | WebContext |
| web | Then^ the response status code should be "#" | Then the response status code should be "200" | WebContext |
| web | Then^ the response status code should not be "#" | Then the response status code should not be "503" | WebContext |
| web | Then^ I should see "string" | Then I should see "Bruce Wayne is not Batman" | WebContext |
| web | Then^ I should not see "string" | Then I should not see "Bruce Wayne is Batman" | WebContext |
| web | Then^ the response should contain "value" | Then the response should contain "hero: 0" | WebContext |
| web | Then^ the response should not contain "value" | Then the response should not contain "hero: 1" | WebContext |
| api | Given^ I authenticated as "user" | And I am authenticated as "bruceWayne" | APIContext |
| api | Given^^^ I call(ed) "value" | And I called "/heroes/list" | APIContext |
| api | Given^^ I call(ed) "value" with the following context^^^: | When I called "heroes/list/query/":  - name - bruce wayne -  - user-agent - Safari WebKit -  | APIContext |
| api | Then^ I get a response with a status code of # | Then I get a response with a status code of 200 | APIContext |
| api | Then^ I get a successful response | Then I get a successful response | APIContext |
| api | Then^ I get a unsuccessful response | Then I get a unsuccessful response | APIContext |
| api | Then^ the response contains the following value(s): | Then the response contains the following values:  - name - bruce wayne -  - user-agent - Safari WebKit - | APIContext |
| api | Then the response contains # resource(s) with the following data: | Then the response contains 5 resources with the following data | APIContext |
| api | Given^^^ I set header "id" with value "value" | And I set header "userId" with value "1" | APIContext |
| api | Given^ I send a requestType^^^ request to "/heroes/list" with values: | Given I send a GET request to "/heroes/list" with values:  - name - bruce wayne -  - user-agent - Safari WebKit - | APIContext |
| api | Then^ the response should contain json: | Then the response should contain json:  { id : 1 } | APIContext |
| api | Then^ the response should not contain json: | Then the response should not contain json:  { id : 1 } | APIContext |
| shell | Given I am in a directory "value" | Given I am in a directory "/user/bwayne/desktop" | ShellContext |
| shell | When^ I run "command" | When I run "cat ./whoIsBatman.txt" | ShellContext |
| shell | Then^ I should see: | Then I should see: """.DS_Store""" | ShellContext |

Again, there are many more step definitions available from running `vendor/bin/behat -di` or `vendor/bin/behat -dl` from the root of the repository. In addition, the comments within the code is highlighted, so the details are helpful. Thanks to [@everzet](https://github.com/everzet)!
