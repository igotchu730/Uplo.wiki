# Uplo
## Feedback Document

### Alon
For my first try I tried just a random picture.

![Screenshot 2025-05-15 183722](https://github.com/user-attachments/assets/fa50b880-3f49-4bb2-ad39-a786d94aef99)
![Screenshot 2025-05-15 184112](https://github.com/user-attachments/assets/53b613ee-a855-4601-b05d-340bc13209c6)

https://uplo.up.railway.app/file/1a07f3f67465f824e97bd5507b9332c1.jpg

Next I tried a bunch of random game clips I have.

![Screenshot 2025-05-15 184223](https://github.com/user-attachments/assets/493c5084-e107-4fa7-b0d7-404c6dc78160)

The pages loads for a long time, but never creates a zip file. It looks like there is a limit to how many files can be zipped.

I tried one file that weighs 1.56 GB.

![Screenshot 2025-05-15 184348](https://github.com/user-attachments/assets/7e868e77-3d90-42e3-9ef8-1b9e45ebe192)

It looks like there is a hidden limit for file weight that the site can't process.

![Screenshot 2025-05-15 184445](https://github.com/user-attachments/assets/5a0208c2-0e61-4df8-8913-17f01ffe5e98)

Daily limit works.

![Screenshot 2025-05-15 184506](https://github.com/user-attachments/assets/b913374b-63f0-46f1-9537-1b14ac496e36)

I tried spamming the title box with text and it freezes the site when you try to use it after.

![Screenshot 2025-05-15 184554](https://github.com/user-attachments/assets/0c24722a-20b4-4b12-8d69-24a4e44f483f)


***
### Devdutt
I was able to bypass the daily limit of three uploads by changing my IP address, other than that I had a very nice experience using the app. I reported the issue on Uplo's GitHub as well.
Video Link:
https://drive.google.com/file/d/1Qc3FejF0Ks9IYq3Hyn_j-rGJa462FhLf/view?usp=drivesd

***
### Gerardo
For my first test, I wanted to check how it deals with an assortment of files. In this case I tried uploading a gif, jpg, png, mp4, mp3, zip, pdf, pptx, docx, and csv it worked as expected.

![Screenshot 2025-05-15 185000](https://github.com/user-attachments/assets/29f7fb94-9060-4d50-8fd4-df7642f8f4eb)
![Screenshot 2025-05-15 185021](https://github.com/user-attachments/assets/bb3a2ffd-480f-44d9-a86e-e04d1ba133a6)

Next I wanted to check the upload limits. After the user passes the limit, this alert pops up, however despite reaching the limit already, the user must still wait in the upload screen.

![Screenshot 2025-05-15 185243](https://github.com/user-attachments/assets/1aba5f5a-4f3d-4758-88a6-88a803d182a8)

I also found this but I am not sure what caused it to happen. It was the same process as above: Try uploading despite already reaching the limit and then try another file.

**Video Demonstration**
https://drive.google.com/file/d/1FDZatTG_-Ih5s9cJzjj9kKEHsJ5Z_dqk/view?usp=sharing

Another thing I looked at was the console output. Users can see information based on the files they add and take off. Note: I am not sure if was not intended or it was a feature.
 

**Video Demonstration**
https://drive.google.com/file/d/1w9oFb7EA5RtN3RqkaGbI9jNVUwGYSn43/view?usp=sharing

Next thing I wanted to test was site navigation, when clicking links everything seems to work well. Except when clicking on About Us, there seems to be an error in console.


**Video Demonstration**
https://drive.google.com/file/d/1SYai83TuDkTADI4EGc61l-d7Cwov4Tdc/view?usp=sharing

The final test I wanted to check was trying to upload a lot of images. It worked extremely well.


**Video Demonstration**
https://drive.google.com/file/d/1qUinJkVXz8K4vBXVWeesi4wAGFBFs0Cm/view?usp=sharing

***
### Gev
To begin, I wanted to test with a simple image file, shown below:

![Screenshot 2025-05-15 190156](https://github.com/user-attachments/assets/4c75b8ff-1488-4fec-a47b-b0b5f0b939a3)
![Screenshot 2025-05-15 190200](https://github.com/user-attachments/assets/397c7ac5-919b-4deb-b6c8-75b625a4b70f)

Image upload worked will with not issues
* Generated link for online viewing:
https://uplo.up.railway.app/file/5a3f147e3d4a402a9b3f3e8816304ba2.png

Upon downloading the image, there was no noticeable drop in quality.

![Screenshot 2025-05-15 190401](https://github.com/user-attachments/assets/2b7c82ba-ecbf-4050-b778-b46db6344668)
![Screenshot 2025-05-15 190406](https://github.com/user-attachments/assets/6310f8df-fc19-44ed-a9fb-8b4c4a18e3c9)

The link also showed the image in iMessage as a preview, which is a very nice quality-of-life feature.

![Screenshot 2025-05-15 190526](https://github.com/user-attachments/assets/862b03ad-6e97-4794-8a87-509e42db43e7)

Next, I wanted to test the limits of the upload size by uploading large files approaching the upload limit when I noticed a discrepancy in the file size indicated on the website and my local device.
* The 500 MB file should be just over 500MB, and the other file should be just over 1.3GB but those aren't the file upload sizes indicated on Uplo.
  * A discrepancy like this may create errors in the event a user uploads a file larger than 2GB and it is not detected by the system.

![Screenshot 2025-05-15 191122](https://github.com/user-attachments/assets/faeffa28-d05d-4b7f-b213-d4466f1499b9)
![Screenshot 2025-05-15 191141](https://github.com/user-attachments/assets/7ca3287d-07ce-4c2f-bb6d-64982112306c)
![Screenshot 2025-05-15 191153](https://github.com/user-attachments/assets/c2fd8e78-c9a6-443e-9e64-cefebb87a477)

Upon uploading my large files, the progress does not seem to update properly because it has stayed at 0% for an extended period of time (approximately 5 minutes) followed by an error screen.
* To see at what file size we begin to see this error, I uploaded progressively smaller files beginning with 1GB, 500MB, and lastly 100MB, which was the only one of the groups that functioned as expected, as seen in the last image.

![Screenshot 2025-05-15 191505](https://github.com/user-attachments/assets/24e3dd5e-7973-4dd4-9082-ecfbc3caaa61)
![Screenshot 2025-05-15 191509](https://github.com/user-attachments/assets/575dc059-6b42-481e-afbf-b16dfe2722e6)
![Screenshot 2025-05-15 191516](https://github.com/user-attachments/assets/94bc7a47-b3e9-48e9-ad0f-92bb2474525b)

Something I considered in my testing was that both the 500MB and 1GB files were compressed .zip files, so I tested a 15MB compressed .zip file to see if that was the root cause of the upload error and that does not seem to be the case.
* The issue seems to be tied to the file size and not the file type.

![Screenshot 2025-05-15 191758](https://github.com/user-attachments/assets/ee464f4a-0ea1-45e1-a99b-87b181df7418)

In my testing, I also discovered a bug that caused the following error screen if the files are moved/deleted between selecting the file and pressing the final uploading button.
* I believe this to be easily fixed if the upload begins automatically after file selection and pressing the button is more like a "finalize upload" button.

![Screenshot 2025-05-15 192233](https://github.com/user-attachments/assets/882085df-bce5-4e23-8660-ae3628764dc1)

After these uploads, my daily limit was reached, as expected.
* They failed uploads were not counted towards my daily limit, which is definitely a plus.

![Screenshot 2025-05-15 192629](https://github.com/user-attachments/assets/bfb261a3-2e21-48f1-9875-cf620d60ad0b)

### Summary of Findings
In summary, Uplo is a great project that is very useful for the transfer of large files, especially when many popular services such as Discord have negligible file transfer size limits without the need to pay, but some issues I found notable were the following: 
* File sizes not being displayed correctly.
* File upload percentage not reflecting the actual upload progress.
* Large files not uploading properly.
* Files not uploading after selection if they are manipulated before pressing "upload"
  * While this may not technically be a "bug", I found it intrusive in the user experience.

***
### Jesus
For my first upload I uploaded a decent size mp4 without issue.

![Screenshot 2025-05-15 193330](https://github.com/user-attachments/assets/1acee9c6-6a6f-47a1-a3fc-237adc6ec007)

I was taken to the page where I could get the share link and download the video.

![Screenshot 2025-05-15 193428](https://github.com/user-attachments/assets/2c9f9800-99ad-4765-958e-f3ed7d8efb54)

I also managed to embed the video/share link without issue to Discord.

![Screenshot 2025-05-15 193527](https://github.com/user-attachments/assets/81d516f4-3204-44fb-8b4e-8527e86c5acd)

I also attempted a much smaller mp4 of a few frames which uploaded without issue however was unable to embed on Discord. The Share link still worked though.

![Screenshot 2025-05-15 193639](https://github.com/user-attachments/assets/44870bc0-6be0-4c1d-b877-79628d4d4c60)

For my last upload I tried uploading multiple thumbnail images by simultaneously selecting multiple files in the file explorer at the same time. I then selected add files to re-add one of the files I already selected. No duplicate file was added to the list but even though they appear to be properly categorized in the upload window when I hit upload only the last png was uploaded.

![Screenshot 2025-05-15 193842](https://github.com/user-attachments/assets/48b97be0-1401-4eda-bd2a-476c59f1b539)
![Screenshot 2025-05-15 193906](https://github.com/user-attachments/assets/7fab7f06-f227-4a32-93c3-b91dfa82b052)

Somethings I might suggest as improvement:
* Be able to drag and drop files into the upload window.
* Be able to see your upload history. As it is now if you lose the link and click off the page you wouldn't be able to find your way back.

***
### Tim
The first thing I tried was uploading multiple files and different types of files and it worked.

![Screenshot 2025-05-15 194103](https://github.com/user-attachments/assets/b4d93afc-c7a1-4b08-a4c2-73a4c07e36e6)
![Screenshot 2025-05-15 194301](https://github.com/user-attachments/assets/2d2cd021-2578-4fb0-bc02-d36e71ff05ed)

I also tested to make sure the 2GB limit worked properly even with multiple files and it worked properly.

![Screenshot 2025-05-15 194638](https://github.com/user-attachments/assets/ce937b5f-4e89-4aa8-b0ea-21ff42d9572a)

The last thing I checked was made sure the program handles duplicates properly and not to add the same file twice. I tested on a pdf and it handled it properly by not adding the same file twice. 

![Screenshot 2025-05-15 194808](https://github.com/user-attachments/assets/25941879-c7bd-439a-ad74-fbc9e30dc299)
