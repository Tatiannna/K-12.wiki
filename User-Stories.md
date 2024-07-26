# User Stories

## Landing Page
* As a user, I want to access a well-designed landing page that provides clear information about the new product and includes easy-to-use call-to-action buttons, so that I can learn more about the product and take the next steps.

Acceptance Criteria:
- [ ] The landing page should have a modern, visually appealing design that aligns with the product’s branding.
- [ ] It should feature a clear and compelling headline and subheadline that convey the product’s value proposition.
- [ ] High-quality images or videos should be included to effectively showcase the product and its benefits.
- [ ] The landing page should include prominent call-to-action buttons (e.g., "Sign Up for a Demo," "login", "signup") that are easy to find and click.
- [ ] The landing page must be fully responsive, providing a smooth experience on desktops, tablets, and smartphones.
- [ ] Page load times should be optimized to ensure quick access and minimal wait times.

## Sign Up
* As a new user, I want to be able to sign up for an account so that I can interact with the platform.
### Acceptance Criteria
- [ ] When I visit the sign-up page, I should see fields to enter my name, email address, password, and confirm password
- [ ] Any invalid input data should trigger error messages to indicate to the user what fields were invalid.
- [ ] Upon successfully entering the data and submitting the form, I should be redirected to the home page.
- [ ] Passwords must meet the minimum complexity requirements (e.g., minimum length, special characters).
- [ ] Email addresses must be valid and unique within the system.

## Login
* As a returning user, I want to be able to log into my account so I can interact with the platform.
### Acceptance Criteria
- [ ] When I visit the login page, I should see fields to enter my email address and password
- [ ] If I enter incorrect credentials, I should see an error message indicating that the login attempt failed.
- [ ] Upon successfully entering the date and submitting the form, I should be redirected to the home page.
- [ ] The login session should remain active until I explicitly log out or the session expires due to inactivity.
- [ ] I can choose to log into the demo user account by clicking on the "demo user" button.

## Feature 1 - Assessments
* As a student, I want to select my grade level from K to 12th and choose a subject from a list (e.g., Reading Comprehension, Math) before submitting an assessment, so that the system can ensure the assessment is appropriate for my grade level and subject of interest.
   * When I am on the home page, I will have to select which grade level to submit an assessment.
      * When I am on the selected grade level page, I will be given a list of subjects to choose either Reading Comprehension or Math.

### Acceptance Criteria
- [ ] If a grade level or subject of interest is not submitted properly, then the user should see error messages indicating what fields are required.
- [ ] An assessment will be generated from an LLM API based on the selected grade level and area of subject.
- [ ] The student will receive a confirmation message indicating that their assessment has been submitted successfully with their responses recorded and ensuring feedback is given.

