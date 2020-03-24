A Describe function: 

Can group related tests together inside one suite. 

Takes name parameter which should describe what the group of tests are for (e.g Addition)

Also a callback function where specific tests are defined with “it”

Your test should be written in the expect parenthesis 

The matcher function (toBe)


# Step One - Structure App, add Enzyme, write first test. 

App.js - 

Set some initial state with count and set to zero. Added a button that once clicked increments the state through the increment function which adds 1 to the value of count and updates the applications state.

App.test.js:

Write a basic passing and failing test. Run tests to ensure they come back passed and failed. 

NPM - Add yarn add enzyme to your project. 

setupTests.Js - Add the following code to ensure that enzyme is set up correctly

    import { configure } from 'enzyme';
    import Adapter from 'enzyme-adapter-react-16';

    configure({ adapter: new Adapter() });

App.test.js:

Import React, shallow from enzyme and App from App 

Structure test. 

Run a shallow render of the App which will allow you to test user components. 

Use wrapper.find to locate the p tag from in App.js and set that to .text

Then expect the text to equal that p tag. 

# Step Two: Further Tests

Note - Can use the simulate() function to simulate DOM events. 

App.test.js: 

New test which tests for button increment.
Test for shallow render of the App
Use wrapper.find to find button.increment 
Simulate a click on increment button 
Wrapper.find to find the p tag again and set to .text
Expect Text to Equal Count: 1

# Step Three: Further Tests (TDD)

Wrote a test for some functionality that doesn’t exist yet (TDD).

App.test.js: 

New test which tests for button decrement.
Test for shallow render of the App
Use wrapper.find to find button.decrement
Simulate a click on decrement button 
Wrapper.find to find the p tag again and set to .text
Expect Text to Equal Count: -1

App.js 

Assign a decrement variable to makeIncrumenter(-1)
Add a button named decrement assigned to this.decrement 

Tests Pass! 

# STEP 4 - Snapshots

Add test renderer via npm to run snapshots 

NPM - yarn add react-test-renderer --dev 

App.test.js

Import renderer from react-test-renderer 

Write the following test at the bottom of the file:

    it('matches the snapshot', () => {
      const tree = renderer.create(<App />).toJSON();
      expect(tree).toMatchSnapshot();
    });

The test will now take a Snapshot. Try changing the name of the Increment and Decerement Buttons. Tests will now fail, this ensures no mistakes made during updating the code. If you’re happy with changes app, but snapshot fails then press “u” in test suite on terminal to update. Then tests will pass.
