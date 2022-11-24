## Use-case Description

In this part of the documentation the high-level use-cases from chapter [High-level use-cases](Requirements) are described in a fully dressed use-case form. This is done to get a better understanding of the functional requirements of the application.

### Search for a sign

Here the use-case *"Search for a sign"* is described. This use-case consist of two parts. Searching for a sign with a word and searching for a sign trough the use of hand shapes and location of the hands.

#### Search for a sign with a word

The user wants to translate a word from their language into their chosen sign language.

<table>
<tbody>
  <tr>
    <td><b>Primary actor</b></td>
    <td colspan="2">User</td>
  </tr>
  <tr>
    <td><b>Brief Description</b></td>
    <td colspan="2">The user wants to know how to do a specific word in a sign language. So the user searches for that word and get a list of video's back depicting how to to perform that sign.</td>
  </tr>
  <tr>
    <td><b>Main Succes Scenario</b></td>
    <td><b>Actor Action</b></td>
    <td><b>System Responsibility</b></td>
  </tr>
  <tr>
    <td></td>
    <td>1. The user searches for a sign by typing in a word </td>
    <td>2. The system shows a list with all the signs that match the search query </td>
  </tr>
  <tr>
    <td></td>
    <td>3. The user selects one of the signs from the list</td>
    <td>4. The system shows the video of the selected sign</td>
  </tr>
  <tr>
    <td><b>Alternative Scenario</b></td>
    <td></td>
    <td>2a. The system can't find any signs matching the search query</td>
  </tr>
  <tr>
    <td></td>
    <td>2b. The user stops searching or tries again and then the use case continues at step 1</td>
    <td></td>
  </tr>
</tbody>
</table>

#### Search for a sign with hand shape

The user wants to know the meaning of a sign.

<table>
<tbody>
  <tr>
    <td><b>Primary actor</b></td>
    <td colspan="2">User</td>
  </tr>
  <tr>
    <td><b>Brief Description</b></td>
    <td colspan="2">The user wants to know the meaning of a sign in their language. The user can search for the sign by giving information of the sign like the location, number of hands, movement direction and hand shape. If all these criteria match a specific sign the user will be redirected to a video page of the selected sign.</td>
  </tr>
  <tr>
    <td><b>Main Succes Scenario</b></td>
    <td><b>Actor Action</b></td>
    <td><b>System Responsibility</b></td>
  </tr>
  <tr>
    <td></td>
    <td>1. The user navigates to the correct page</td>
    <td>2. The system shows multiple options for the location where the sign could take place, like the head or the stomach</td>
  </tr>
  <tr>
    <td></td>
    <td>3. The user selects a location</td>
    <td>4. The system asks how many hands where used for the sign</td>
  </tr>
  <tr>
    <td></td>
    <td>5. The user gives the amount of hands used</td>
    <td>6. The system shows different movement directions for the sign</td>
  </tr>
  <tr>
    <td></td>
    <td>7. The user selects a movement direction that corresponds to the sign</td>
    <td>8. The system shows multiple hand shapes that could be used in the sign</td>
  </tr>
  <tr>
    <td></td>
    <td>9. The user selects a hand shape</td>
    <td>10. The system shows information of the sign that matches the given input</td>
  </tr>
  <tr>
    <td><b>Alternative Scenario</b></td>
    <td></td>
    <td>4a/6a/8a The system has found a limited size of signs matching the given input and shows a list of these signs instead of asking for more options </td>
  </tr>
  <tr>
    <td></td>
    <td>4b/6b/8b The user selects a sign from the list</td>
    <td>4c/6c/8c The system shows information of that sign</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>10a. The can't find any signs matching the given input</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>10b. The system discards the last given input and shows all the now matching signs. If there are no matching sign the system repeats this step</td>
  </tr>
  <tr>
    <td></td>
    <td>10c. The user selects a sign from the given list. If no signs match the users intent than the user can stop searching or tries again and the use case starts at step 1</td>
    <td></td>
  </tr>
</tbody>
</table>

[Previous page](Requirements)
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Back to home](Home) 
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Next page](System_context)

<!-- <table> -->
<!-- <tbody> -->
<!--   <tr> -->
<!--     <td><b>Primary actor</b></td> -->
<!--     <td colspan="2">User</td> -->
<!--   </tr> -->
<!--   <tr> -->
<!--     <td><b>Brief Description</b></td> -->
<!--     <td colspan="2"></td> -->
<!--   </tr> -->
<!--   <tr> -->
<!--     <td><b>Preconditions</b></td> -->
<!--     <td colspan="2"></td> -->
<!--   </tr> -->
<!--   <tr> -->
<!--     <td><b>Postconditions</b></td> -->
<!--     <td colspan="2"></td> -->
<!--   </tr> -->
<!--   <tr> -->
<!--     <td><b>Main Succes Scenario</b></td> -->
<!--     <td><b>Actor Action</b></td> -->
<!--     <td><b>System Responsibility</b></td> -->
<!--   </tr> -->
<!-- </tbody> -->
<!-- </table> -->
