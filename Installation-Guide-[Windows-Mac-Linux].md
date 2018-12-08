# Minimum System Requirements
Supported OS: Windows. For now, MacOS and Linux users will need to compile from source.
If your computer can run WoW then you can run this.

# Windows Installation

1. Download the [latest WoA release](https://github.com/WorldofAddons/worldofaddons/releases/latest)
<img align="center" src="https://i.ibb.co/yk8YdVQ/download.png">

2. Extract the contents of the .zip file to any location. World of Addons for Windows is a portable package.

<img align="center" width="700" height="260" src="https://i.ibb.co/xM2V87n/extract.png">

<br></br>

3. Enter the location where you extracted the World of Addons Folder. Launch World of Addons by double-clicking `WorldOfAddons.exe`

     * Note: If following message pops up, click "More Info" and then "Run Anyway". More information: [Issue: #44](https://github.com/WorldofAddons/worldofaddons/issues/44)

<img align="center" width="304" height="240" src="https://raw.githubusercontent.com/WorldofAddons/worldofaddons.github.io/master/images/more-info.png">
<img align="center" width="304" height="240" src="https://raw.githubusercontent.com/WorldofAddons/worldofaddons.github.io/master/images/Run-anyway.png">

<br></br>
4. Click the Settings Icon in the top left corner and make sure the Install Location is set to your World of Warcraft Addon folder.
<img align="center" src="https://i.ibb.co/98ZRnJ7/image.png">

## Updating World of Addons on Windows
World of Addons is a portable package that is not installed. Currently we do not have a system to automatically download new versions. To update World of Addons, users must download new releases and delete the old one. So long as users do not delete `addons.json` see [Wiki: Advanced Usage](https://github.com/WorldofAddons/worldofaddons/wiki/How-to-Use-World-of-Addons#advanced-usage) all World of Addons versions should be able to detect what addons are installed.

1. To update World of Addons, delete the folder extracted in Step 2 of [Wiki: Windows Installation](https://github.com/WorldofAddons/worldofaddons).

2. Repeat [Wiki: Windows Installation](https://github.com/WorldofAddons/worldofaddons) with the new release. 

# MacOS and Linux Installation
World of Addons is cross-platform, but for now you will need to [build World of Addons from source](https://github.com/WorldofAddons/worldofaddons/wiki/Building-World-of-Addons-from-Source).

World of Addons releases for Windows are automatically tested and packaged using [AppVeyor](https://ci.appveyor.com/project/khlam/worldofaddons-7jvip). We plan to use TravisCI to automatically release for MacOS or Linux, but we haven't had time to do this yet. Pull requests are welcome!