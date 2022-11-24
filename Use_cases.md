## Use-case Description

In this part of the documentation the high-level use-cases from chapter [High-level use-cases](./Requirements.md) are described in a fully dressed use-case form. This is done to get a better understanding of the functional requirements of the application.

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
    <td><b>Preconditions</b></td>
    <td colspan="2">The sign is available in the Signbank database</td>
  </tr>
  <tr>
    <td><b>Main Succes Scenario</b></td>
    <td><b>Actor Action</b></td>
    <td><b>System Responsibility</b></td>
  </tr>
  <tr>
    <td></td>
    <td>1. The user searches for a sign by typing in a word </td>
    <td>2. The app shows a list with all the signs that match the search query </td>
  </tr>
  <tr>
    <td></td>
    <td>3. The user selects one of the signs from the list</td>
    <td>4. The app shows the video of the selected sign</td>
  </tr>
  <tr>
    <td><b>Alternative Scenario</b></td>
    <td></td>
    <td>2a. The app can't find any signs matching the search query</td>
  </tr>
  <tr>
    <td></td>
    <td>2b. The user stops searching or tries again and then the use case continues at step 1</td>
    <td></td>
  </tr>
</tbody>
</table>

#### Search for a sign with hand shape

<table>
<tbody>
  <tr>
    <td><b>Primary actor</b></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><b>Brief Description</b></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><b>Preconditions</b></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><b>Postconditions</b></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><b>Main Succes Scenario</b></td>
    <td><b>Actor Action</b></td>
    <td><b>System Responsibility</b></td>
  </tr>
</tbody>
</table>

[Previous page](https://github.com/Signbank/sign-app/wiki/Requirements)
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Back to home](https://github.com/Signbank/sign-app/wiki/Home) 
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;
[Next page](https://github.com/Signbank/sign-app/wiki/System_context)
