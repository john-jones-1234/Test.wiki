```gherkin
Feature: Arrange a viewing
	As a buyer or tenant,
	I want to be able to arrange a viewing.

@buyer @tenant @viewing @story_11328 @story_11481
Scenario: A buyer or tenant will view a diary based on agent/viewing assistant and seller(exclusions) availability when the viewings are agent managed
	Given I am logged in as a buyer or tenant
	And I am viewing the details for a property for sale
	And The property for sale's viewings are being managed by the agent
	When I choose to look at the viewing diary for this property
	Then The diary will be based on the availability of agent/viewing assistant and seller
```