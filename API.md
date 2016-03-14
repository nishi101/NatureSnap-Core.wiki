<table>
  <tbody><tr>
  	<th>Name</th>
    <th>API Endpoints</th>
    <th>Parameters</th>
    <th>Type</th>
    <th>Format</th>
  </tr>
  <tr class="done">
  	<td>Search</td>
    <td>/searchPhoto.php</td>
    <td>search</td>
    <td>GET</td>
    <td>JSON</td>
  </tr>
    <tr class="done">
  	<td>Latest Photos</td>
    <td>/latest.php</td>
    <td>limit</td>
    <td>GET</td>
    <td>JSON</td>
  </tr>
    <tr class="done">
  	<td>Login</td>
    <td>/login.php</td>
    <td>username, password</td>
    <td>POST</td>
    <td></td>
  </tr>
  <tr class="done">
  	<td>Register</td>
    <td>/register.php</td>
    <td>name, last_name, email, username, password</td>
    <td>POST</td>
    <td></td>
  </tr>
  <tr class="done">
  	<td>Image Upload</td>
    <td>/imageUploader.php</td>
    <td>filename, description</td>
    <td>POST</td>
    <td>[error,success:id]</td>
  </tr>
    <tr class="done">
  	<td>Image Delete</td>
    <td>/deletePhoto.php</td>
    <td>photo_id, username, user_id</td>
    <td>POST</td>
    <td></td>
  </tr>
      <tr class="done">
  	<td>Image Update</td>
    <td>/updateImage.php</td>
    <td>photo_id, filename, username, user_id</td>
    <td>POST</td>
    <td></td>
  </tr>
</tbody></table>