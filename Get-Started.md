#Get Started
Hit the ground running. Install all dependancies with composer (may require a php installation, see [php-documents](http://php-osx.liip.ch/)).

From the root of the project, run:

	php composer.phar install

*or, if you've cloned/forked this repo before, run:*

	php composer.phar update


**Running your first suite as easy as running two command lines.**

1. For testing against the `cloud`:

		./saucey drunk @<tag> <environment> <browser>

2. For testing `locally`:

		./start_selnium <environment>

	*then*

		./saucey sober @<tag> <browser>

#Examples
##Local w/ [Selenium](http://docs.seleniumhq.org/) - Tipsy

1. View saucy intro by running:

		./saucey

2. Start selenium via:

		./start_selenium mac

3. Open a new tab with `CMD` + `T`
4. Run a sanity suite via:

		./saucey tipsy api chrome

5. Open a new finder window, then open `reports/check_suite/report.html`
6. Press "Feature: I want to make sure this test suite is up and running" to open detail view for that test suite. You should see a bunch of tests like:

```gherkin
Feature: SOAP & REST API Funtionality

  As a tester
  I want to make sure api features are up and running
  So that I can automate continuous integration and regression tests using it

    @api @get
    Scenario: Make and validate a GET request
      Given send a GET request to "/comments?postId=1&id=1"
      Then  the response code should be 200
      And the response should contain json:
      """
        [
          {
            "postId": 1,
            "id": 1,
            "name": "id labore ex et quam laborum",
            "email": "Eliseo@gardner.biz",
            "body": "laudantium enim quasi est quidem magnam voluptate ipsam eos\ntempora quo necessitatibus\ndolor quam autem quasi\nreiciendis et nam sapiente accusantium"
          }
        ]
```

##Cloud w/ [SauceLabs](saucelabs.com) - Drunk
1. Sign up and register for a FREE [SauceLabs](https://saucelabs.com/) account.
2. Get your username and api-key. *Should be available via /account.* Copy the info into your clipboard.
3. Download the REQUIRED behat.yml from [source](http://testweb.pw/adcade/Default/behat.yml)
4. Open the file with your favorite IDE and replace username:api-key with your real user name and api-key. Save.
5. View saucy intro by running:

		./saucey

6. Run a sanity suite via:

		./saucey drunk web mac chrome