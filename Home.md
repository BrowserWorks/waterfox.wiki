# Waterfox 68 Add-ons

The Thunderbird team have put [_**a lot of effort**_](https://developer.thunderbird.net/add-ons/upgrading-add-ons-for-tb68) into maintaining support for overlay and bootstrap extensions and have done an incredible job. Waterfox uses that code to enable the same support. This page uses documentation (modified to suit Waterfox) from Thunderbird to list changes made since the Quantum project and how to update older legacy extensions to work in the upcoming version of Waterfox.

## Required Changes

There are two types of changes which might be required to make your legacy extensions compatible:

* Overlay extensions need to engage the new overlay loader. The overlay loader is a component that takes XUL code as written in an overlay extension and applies it to the UI. The Thunderbird team have built a new overlay loader to replace as much of the removed code as possible.

[→ Engage the new overlay loader](https://github.com/MrAlex94/Waterfox/wiki/Engage-the-new-overlay-loader)

* All extensions need to be updated to reflect changes in Gecko, like renamed/replaced API calls, removed support for some XUL elements (need to use HTML elements now) and much more. 

→ List of changes in core up to Gecko 68

## Example of ported add-ons compatible with Waterfox 68.

[xiaoxiaoflood](https://github.com/xiaoxiaoflood) has ported some popular [legacy extensions](https://github.com/xiaoxiaoflood/firefox-scripts/tree/master/extensions) which are compatible with Waterfox 68.

It's recommended to download and see the changes made for an idea how to port older add-ons to work with Waterfox 68. Complex ones such as Greasemonkey are a good start as they have plenty of changes made to work.

To install them in Waterfox 68 Alpha:

1. Download the XPI, e.g. S3Download -> s3download.xpi -> 'View Raw' or 'Download' button
2. Go to about:addons -> ⚙️ -> Install Add-on From File
![Screenshot](http://i66.tinypic.com/t526a9.png)
3. Accept permissions and you're done!
![Screenshot](http://i64.tinypic.com/15wjrqq.jpg)
