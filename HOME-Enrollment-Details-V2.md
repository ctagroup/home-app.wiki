<table>
<tr>
  <td><b>User Perspective</b> </td>
  <td> <b>HOME methods</b> </td>
</tr>
<tr>
<td>Enrollment Step 1 Create enrollment- For single person</td>
  <td>Enrollment Step 1 Create enrollment- For single person </td>
</tr>
<tr>
<td><ul>
  <li>User searches and Selects Client</li>
  <li>Navigates to client </li>
  <li>Navigates to Enrollment Tab</li>
  <li>Clicks Add new Enrollment Button</li>
<li>Pop Up with fields  </li>
<ol>--- Dropdown: “Select Project”</ol>
<ol> ---Date Picker “Enter Project start date” </ol>
<ol>---Boolean, “Is the client Enrolling alone?” Yes/No</ol>
<ol>---Button, “Save and continue”</ol>
 <li>Collect Intake Information</li>
  <li>Save and Submit Button at the bottom./li>
<li>User redirected to Client Profile </li>
</td></ul>

<td><ul>
  <li>User uses client search and navigates to client profile.</li>
  <li>Client profile loaded based on dedupe ID showing ID of latest client </li>
  <li>Switch to enrollment Tab, load all existing enrollments with the following heading, Project Name, Project Start Date,Project End Date Edit Enrolment(button), Update(button), Exit(button), Delete(button)</li>
  <li>Clicks Add new Enrollment Button</li>
<li>Top of enrollment section, below profile summary, above Enrollment Table = New Enrollment Button. </li>
<li>Pop up requirements. </li>
<li>Select Project, </li>
<ol>--- projects should be equal to the project the user is set up for, as in their agency. IE if a user has access to more than 1 agency they must switch to that agency at the top of the page in order to have access to those projects. In the dropdown</ol>
<ol>--- Survey is tied to project, We need a screen to do this, for example, if agency has 3 projects, they may each have a separate survey selected for an enrollment. 99% of cases there will only be 1 </ol>
<li>Enter project start date, </li>
<ol>--- This date will go into the enrollment, should default as today’s date, but editable. </ol>
 <li>Is client Enrolling alone,</li> 
<ol>---If No,This will lead us to the creation of a household enrollment, which is detailed below.</ol>
<ol>---If Yes, Skip household creation.</ol>
 <li>Save and Continue, once this is clicked, several things must happen,</li>
<ol>---Check Client Schema Version, to see if they are the correct Version for the Survey. IF the client is not the correct version, a new client ID must be created in the proper schema, and survey information must be tagged to new schema.</ol>
<ol>---Load appropriate Survey based on Project Selected.</ol>
<ol>---Data collection Occurs, same as normal.</ol>
<ol>---On save and submit enrollment, HUD questions will be submitted to the enrollment endpoints using the hmis api, and the entire survey must be submitted to the survey schema at the same time.</ol>
<ol>---It is important to note that for some questions we must first submit the enrollment, wait to get the enrollment ID then post using the enrollment ID for those questions. ExampleIincome, must be submitted under  </ol>
<ol>---_POST/clients/{clientid}/enrollments/{enrollmentid}/incomeandsources_</ol> 
</td></ul>

<td><ul>
<tr>
<td>Enrollment Step 2, Update user Experience</td>
  <td>Enrollment Step 2, update  HOME Methods. </td>
</td></ul>
</tr>
<tr> 
<td>
<li>User searches and Selects Client </li>
<li>Navigates to client  </li>
<li>Navigates to Enrollment Tab </li>
<li>Locates appropriate enrollment by reviewing the enrollments table. </li>
<li>Clicks the Update Button. </li>
<li>Pop up </li>
<ol>---Boolean: “Is this an annual assessment?” Yes/NO</ol>
<ol>---Date Picker: “Date of update”</ol>
<ol>---Boolean: Was there a change in family composition? Yes/No</ol>
</td></tr>
</table>