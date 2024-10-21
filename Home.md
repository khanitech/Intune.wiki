## Welcome to the khanitech/Intune wiki!

Until I add additional projects under this repo. This part of the Wiki will cover BlankShot, and how to use it to integrate Root3 with Intune.

Thanks to Konstantinos B. for assisting me with testing and configuration.

### Links
BlankShot project:
https://github.com/khanitech/Intune/tree/main/BlankShot

Root3 App Catalog:
https://www.root3.nl/en/app-catalog/
https://docs.appcatalog.cloud/integration-guides/microsoft-intune

### Prerequisites: 
* Intune MacOS environment
* MacOS device enrolled in Intune
* Root3 App Catalog installed and configured on the device




### How to use BlankShot to add Root3 Applications to Intune Company Portal.

First you need to navigate to Apps/MacOS in Intune. Then click + Add. Select MacOS App (PKG). Intune allows us to upload unsigned .pkg files now.

![image](https://github.com/user-attachments/assets/d26dfeb7-d6f0-415b-82d0-86d3e46fb3ab)


Upload blankshot.pkg
![blankshotupload](https://github.com/user-attachments/assets/95673143-0a13-4566-9d81-52d9bcc3c889)


During the application configuration pages. You should ensure a few things are configured for the specific App you want to deploy. Here I have renamed the app from the assigned blankshot.pkg to Audacity. As well I have filled in the obligatory fields. The end user will see the Name, description and publisher within company portal.
![image](https://github.com/user-attachments/assets/e2c50541-8986-4e69-96a6-298d85bb4915)


The script segment is where we will put our actual install payload. Pre-install script has the #!/bin/zsh convention. Since you need something within both script fields, even if you just use one of them. 
In the Post-install script, I have just used the default Root3 application install script with the Audacity bundle ID. Documentation can be found here: https://docs.appcatalog.cloud/integration-guides/microsoft-intune

```
#!/bin/zsh --no-rcs

# Install App Catalog when not installed yet
if [[ ! -f "/usr/local/bin/catalog" ]]; then
  curl -sSL https://cdn.appcatalog.cloud/install_app_catalog.zsh | zsh
fi

# Install app
/usr/local/bin/catalog --install "BUNDLE_IDENTIFIER"
```

![image](https://github.com/user-attachments/assets/731998a0-f656-4fc4-921e-1023e05fc2b1)


Set the required MacOS version for the application.
![image](https://github.com/user-attachments/assets/14e521c8-193a-4231-8f08-780f0e3d1533)


Detection rules can easily be set up by removing com.khanitech.blankshot. Then inserting the bundle ID of the application, such as org.audacityteam.audacity used here. Set the App version to 1. Then make sure you have set Ignore app version to yes. This is because Root3 automatically updates the applications. And we can ignore this value.
![image](https://github.com/user-attachments/assets/2ab5f5f3-f46a-4f61-a877-9c2382a4e1ce)

Set up user/group scoping and you are done :)