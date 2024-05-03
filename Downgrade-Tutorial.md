## How to downgrade roblox while krampus is not updated?

This question is asked a lot, so I decided to make a simple tutorial for this (well simple if you have more than 3 working brain cells)

This tutorial will involve 3 steps:
1. Obtaining the right version hash
2. Downloading the right version
3. Replacing files in your roblox directory

### 1. Obtaining the right version hash

Firstly we need to get the version hash of the version before roblox updated, there are lot of ways to do this but I will use the most reliable one.

We will use the DeployHistory.txt to get the right version hash, so visit it here: https://setup.rbxcdn.com/DeployHistory.txt

DeployHistory.txt is basically list of all versions roblox ever released.

Once you visited the site, scroll down all the way down and then look at the entries
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/54390115-0da6-4811-ba6a-a03c5abbec5a)

And we will see something like this, these entries tell us what type of roblox was released, when they were released and most importantly tell us their version hash.

We need to make sure you are looking for the right roblox release type, so here is list of them:

**Types of roblox releases**
1. WindowsPlayer - Roblox Game Client for Windows
2. Studio64 - Roblox Studio for Windows
3. MacPlayer - Roblox Game Client for Mac
4. MacStudio - Roblox Studio for Mac

We are interested in WindowsPlayer, which is the classic web client for windows.
There are quite lot of them because roblox usually updates **every wednesday**

I have highlighted few version releases for the WindowsPlayer so you can get idea of how they look
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/e96661e5-5494-4b2c-9a0a-9c99e9e8b427)

Now let's locate current roblox release, we can do this simply by looking at the latest WindowsPlayer release.
So in our case, it is this one
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/9c5a13d0-daa0-4ff1-b496-e5602598fc93)

You can also locate it by looking at the release date.

**However to verify if this is the current version, we need to check if this version is on the LIVE build channel**

To do this copy the version hash.

The version hash is the "version-" thingy we see right after the release type
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/4c30b819-b5be-4d9f-b374-690cc732d595)

So let's type down the version hash of the version we saw as the latest one: version-7d64f40489634ca5 **(THIS IS JUST EXAMPLE, DO NOT USE MINE)**

We will use Roblox API to see the version hash of latest version on the LIVE build channel, so visit this page: https://clientsettings.roblox.com/v2/client-version/WindowsPlayer/channel/LIVE

As you can see they match, so this is inneed the latest roblox version

![image](https://github.com/Pixeluted/KrampUI/assets/78791776/1514a745-9296-4222-a0bb-f21508e70301)

If your one didn't match, just copy the clientVersionUpload from the API and find it in DeployHistory.txt site (use CTRL + F).

Now that we identified latest roblox version hash, we can get the one before roblox updated, this is usually the one right before it.
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/327979a4-446b-4752-a90d-5a9ad5918c72)

Copy this version hash and now we can move onto downloading the right version.

### 2. Downloading the right version

To download the right version for our downgrade we will use this site called rdd.latte.to

Please visit it here: https://rdd.latte.to/ (if the site is down you can use https://rdd.pixeluted.com too)

On this site, all we need to do is paste the version hash we got from step 1 and just click download
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/9653a900-0b7d-46ad-a412-12b9569dc073)

Once you click download, you will need to wait for it download and once it is done, you will be asked on where to save it.

I recommend saving it on desktop since its going to be easier to work with.
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/c28af797-1678-40d9-ac6c-f2167c24b186)

Now that we have the downloaded version here, we will extract it to a normal folder with 7zip or winrar (doesnt matter which one)
And you will end up with this folder

![image](https://github.com/Pixeluted/KrampUI/assets/78791776/cc205097-1262-4327-8b8a-087b93b3e20d)

You can now delete the .zip file since it's going to be useless.

We can now move to the step 3 of Replacing files in your roblox directory

### 3. Replacing files in your roblox directory

**Firstly make sure your roblox is updated to the latest version! You can do this by opening roblox**

Now we need to locate folder where are you roblox versions stored, which will depend on if you are using bloxstrap or not:

Without bloxstrap: `C:\Users\YOUR_USER\AppData\Local\Roblox\Versions`

With bloxstrap: `C:\Users\YOUR_USER\AppData\Local\Bloxstrap\Versions`

Now that you are in versions folder, locate the folder with the name of the latest roblox version hash.
In my case it's this one:
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/17e3b8f4-f721-4b58-a013-ef28c82543e2)

Now open the folder and delete everything there
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/1f3ca6e8-9994-46f5-8738-23f408415049)

Now copy all files in the folder we downloaded in step 2
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/85bf9088-ef55-4c5a-bb6b-4417de5f80b4)

And paste it into the folder we just deleted all files from
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/e99f660a-692b-4151-aea0-be69b4717374)

And you have successfully downgraded roblox! You should now be able to use krampus again until it updates!

After krampus updates, you can either delete the folder we just pasted files into

Or if you use bloxstrap, you can go into bloxstrap menu -> behaviour -> toggle force roblox reinstallation
![image](https://github.com/Pixeluted/KrampUI/assets/78791776/1d12d0bd-c7e7-4dc3-9688-ba77dbf35eb5)


**IF YOU GET ERROR "YOUR ROBLOX VERSION SEEMS TO BE OUT OF DATE", THEN ROBLOX FORCED NEW VERSION AND YOU NEED TO WAIT FOR KRAMPUS TO UPDATE!**