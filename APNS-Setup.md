Apple Push Notification Service (APNs) is the transport method that Rover uses for iOS notifications.

## Get your Certificate from Apple
Before you can integrate Rover into your iOS apps, there are a handful of steps you must take on the Apple end of things, which require membership in the iOS Developer Program.

You will complete the following steps in the [Apple Developer Member Center](https://www.google.ca/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjujpDFrbfNAhWLz4MKHYubDisQFggbMAA&url=https%3A%2F%2Fdeveloper.apple.com%2Faccount%2F&usg=AFQjCNEYcjTv3BrprwaXyP9RlsLiIiEM-g&bvm=bv.124817099,d.aXo) to obtain the certificate that is required to use APNS.

#### Find Your Application
1. In the Apple Developer Members Center, click on Identifiers under iOS Apps.
![](https://images-rover-io.imgix.net/wiki/apns1.jpg)
2.  Locate your application in the list. (If you haven't created an app yet, click the **+** symbol and fill out the form, making sure to check the Push Notifications checkbox.)
![](https://images-rover-io.imgix.net/wiki/apns2.jpg)
3. Click on your app to expand to see that push notifications have a yellow or green status icon. Click Edit.
![](https://images-rover-io.imgix.net/wiki/apns7.jpg)

#### Create the Certificate

4. Scroll down to the Push Notification Settings. Under Production SSL certificate  click **Create Certificate**

![](https://images-rover-io.imgix.net/wiki/apns8.jpg)

5. Follow the instructions Apple has provided on the following page. At the end of those steps, you should have a **CertificateSigningRequest.certSigningRequest** file ready to upload for the next step. Click **continue**

![](https://images-rover-io.imgix.net/wiki/apns9.jpg)

6. Using the Certificate Signing request that was just created, upload it to generate the APNS Push SSL certificate.

![](https://images-rover-io.imgix.net/wiki/apns10.jpg)

7. On the next page, click the **download** button to download your certificate. Now you have a certificate, **BUT** before you can add it to Rover, you must export it to a .p12 file.

![](https://images-rover-io.imgix.net/wiki/apns11.jpg)

## Generating the .p12 file

1. Double click the .cert file and it will open keychain access if you didn't already have it open from previous steps. Under **Category** on the left, click on **My Certificates**. Find the certificate you just created and select it.
![](https://images-rover-io.imgix.net/wiki/apns12.jpg)
2. With your certificate selected that was just added to Keychain Access, go to **File** -> **Export Items...** from the menu. Be sure that you have selected the certificate from the My Certificates under the Category menu on the lower left-hand side. If My Certificates is not highlighted, you will not be able to export the certificate as a .p12 file.
![](https://images-rover-io.imgix.net/wiki/apns13.jpg)
3. When saving the file, use the Personal Information Exchange (.p12) format.
![](https://images-rover-io.imgix.net/wiki/apns14.jpg)
4. Click Save. You will be asked to add a password to this file. Use whatever password you like. **IMPORTANT**: This is the password you will use when uploading the file to Rover.
Congratulations, you've successfully created a APNS certificate! Finally we will integrate this into the Rover CMS.

## Integrating with Rover

1. In the Rover Settings app click on iOS.
![](https://images-rover-io.imgix.net/wiki/apns16.jpg)
2. Click on the **+ sign** to bring up the APNS form.
![](https://images-rover-io.imgix.net/wiki/apns17.jpg)
3. Add the .p12 certificate file you have generated, and fill in the password you set on it from keychain in the previous step. Click save.
Congratulations, you are now ready to send notifications to iOS devices from Rover.