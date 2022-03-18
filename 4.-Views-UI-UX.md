# UI/UX
![](https://github.com/jav099/PrettyRadom/blob/main/images/Flow.png)
Figma Diagram:

## Sign-In
* Sign into an existing account → library page with their own models and preset models
* Create a new account → sign-up page to fill in their profile information
* Continues as guest → library page with preset models only

<img src="https://github.com/jav099/PrettyRadom/blob/main/images/signin.png" width="300">

## Library 
[View](Radom/Radom/MainView.swift)
[Functionality](Radom/Radom/LibraryModel.swift)
[Thumbnail Generator](Radom/Radom/ThumbnailGenerator.swift)

* Bottom menu bar (stays on every screen except AR):
   * Edit profile information
   * Search for other users’ profiles
   * Open AR environment
   * Open library page
* Large green “+” allows the user to upload airdropped 3D furniture models files from Files app
* Click on any model in library → model is shown in AR environment

<img src="https://github.com/jav099/PrettyRadom/blob/main/images/lib.png" width="300">

## Upload via files
[Functionality](Radom/Radom/LibraryModel.swift)
[Thumbnail Generator](Radom/Radom/ThumbnailGenerator.swift)

* Click green “+” the upload button → open the DocumentPicker from the Files app
  * Choose a .usdz file to upload
* Then, input the name and description

<img src="https://github.com/jav099/PrettyRadom/blob/main/images/addding files.png" width="300">

## AR
[view](Radom/Radom/RealityKitView.swift)

* View the AR environment
* Click the green “+” button add/switch the model(s) that are showing in AR
* Use gestures to rotate models

<img src="https://github.com/jav099/PrettyRadom/blob/main/images/ar2.png" width="900">

## Search
* Click search tab on menu bar → type in other users’ usernames to look for their profiles (ie IKEA)
* On the other account, users see the account’s furniture
  * Click any furniture → see its description and thumbnail image and can add it to their library

<img src="https://github.com/jav099/PrettyRadom/blob/main/images/search.png" width="300">









    


