# Author an Unique Experience with Visual Experience Composer
## Step 1: Log in to Experience Cloud
* Go to http://marketing.adobe.com/
* Click on `Sign in with an Adobe Id`
* Type the username and password provided on the sheet.

## Step 2: Enter into VEC
Click on the 9 dots from the right corner from menu bar and choose Target.
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec2.png)

Click on the 'Target' card. You will now be taken to the Target user interface.
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec3.png)

## Step 3: Create an Experience Targeting (XT) Activity
* Click the blue 'Create Activity' button and then select Experience Targeting.
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec4.png)
 
* Select the 'Visual' option
* Copy url of your localhost application from home path(_http://localhost:3000/#/home_) and paste it into `Activity Url` input, after that click the blue `Next` button
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec6.png)

_** !!! Load Unsafe Scripts**_
* If you see a `security notification` while loading your localhost page, please click on it and select `Load Unsafe Scripts`. These scripts needs to be loaded in order to do visual authoring over your site.
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec7.png)
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec8.png)

## Step 4: Create an Experience
Now, that BumbleBee Site was loaded in VEC, you should be able to customize a new Experience.
Scroll a little, and click on BumbleBee title, then select `Edit Text/HTML`.
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec9.png)

* Change text to `Promotion!!! Get 20% off any BumbleBee toy `
* Add a background color to your text, I've choose red :) 
* Click on blue `Next` button
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec10.png)

## Step 5: Create and add a customized Audience
To target a specific group of users, we'll create a specific Audience.
* Click on 3 dots button from `All Visitors` box and choose `Replace Audience` 
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec11.png)
* Click on `+ Create Audience` button
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec12.png)

Now you are on `Create Audience` Form:
* Check `Save to Audience Library` option
* Give your audience a name, like `target-audience+XX` - _XX is your number_
* Click on `+ Add Rule` button 
* Choose `Site Pages` option
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec13.png)

Your experience will be showed only when users will be on `home` page.
* Compose your first Rule so that it will check if Current Page Hash Fragment contains `home`
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec14.png)

* Click on `Add Rule` button
* Choose `Custom` rule type option
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec15.png)
* Compose your second Rule so that it will check if `target-global-mbox` param `accountId` equals to your number `XX`
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec16.png)
* Click on blue `Save` button from right upper corner of popup create dialog


* Select your audience from the list of available audiences: `target-audience+XX` - _XX is your number _
* Click on blue `Done` button
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec17.png)

## Step 6: Save your Activity
Now your Activity configuration screen should look like this:
* Click on the left upper corner `Untitled Activity` and rename your activity to `L747-activity+XX` - _XX is your number _
* Click on blue `Next` button
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec18.png)

## Step 7: Set up Goal Metric
* Choose `Conversion` as measure
* Choose `Viewed an mbox` as goal
* Choose `**any mbox**`
* Click on blue `Save&Close` button
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec19.png)

## Step 8: Activate your Activity
Your activity is saved and you need to activate it.
* Find your activity from the list of Activities, by your XX number.
* Go mouse over it and click on `Play` icon button to activate it
![](https://github.com/adobe-target/summit-wiki-img/blob/master/2018-L747/a5-vec20.png)

## Step 9: Verify your AB Test
* Go to http://localhost:3000/#/home in your browser or refresh the page if you already have it open.
* You should now be seeing your experience.





