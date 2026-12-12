---
title: Deploying Jamf App Catalog apps on macOS Golden Gate using Blueprints in Jamf Pro
url: https://derflounder.wordpress.com/2026/12/11/deploying-jamf-app-catalog-apps-on-macos-golden-gate-using-blueprints-in-jamf-pro/
source: Der Flounder
date: 2026-12-11
fetch_date: 2026-12-12T16:11:52.210987
---

# Deploying Jamf App Catalog apps on macOS Golden Gate using Blueprints in Jamf Pro

# [Der Flounder](https://derflounder.wordpress.com/)

Seldom updated, occasionally insightful.

* [Home](https://derflounder.wordpress.com/ "Home")
* [About](https://derflounder.wordpress.com/about-2/)
* [Contact](https://derflounder.wordpress.com/contact/)

[Home](https://derflounder.wordpress.com/ "Go to homepage")
> [Jamf Pro](https://derflounder.wordpress.com/category/jamf-pro/), [Jamf Pro Blueprints](https://derflounder.wordpress.com/category/jamf-pro-blueprints/), [Mac administration](https://derflounder.wordpress.com/category/mac-administration/), [macOS](https://derflounder.wordpress.com/category/macos/) > Deploying Jamf App Catalog apps on macOS Golden Gate using Blueprints in Jamf Pro

## Deploying Jamf App Catalog apps on macOS Golden Gate using Blueprints in Jamf Pro

December 11, 2026
[rtrouton](https://derflounder.wordpress.com/author/rtrouton/) [Leave a comment](#respond)
[Go to comments](#comments)

One of the management options Jamf Pro [now provides with Blueprints](https://learn.jamf.com/r/en-US/jamf-pro-blueprints-configuration-guide/2026-12-08) is using DDM declarations to [deploy both apps from Jamf’s Jamf App Catalog or from Apple’s App Store](https://learn.jamf.com/r/en-US/jamf-pro-blueprints-configuration-guide/App_Distribution_in_Blueprints). [Jamf’s documentation lists macOS 14.x and later as being supported](https://learn.jamf.com/r/en-US/jamf-pro-blueprints-configuration-guide/Jamf_App_Catalog_App_Management_Limitations), so app deployments using this method should work for Macs running macOS Sonoma and later. For more details, please see below the jump.

In this example, I’m choosing to deploy [Google’s Chrome browser](https://www.google.com/chrome), which is a free web browser available for macOS and one of the software options in the [Jamf App Catalog](https://learn.jamf.com/r/en-US/jamf-app-catalog/App_Installers_Software_Titles). Chrome in this case is being deployed to macOS Golden Gate 27.2.1.

As of Jamf Pro 11.34.1, there is not a Blueprints template available for creating blueprints which deploy Jamf App Catalog apps so the blueprint will need to be configured manually. To do this, use the following procedure:

1. Log into Jamf Pro.

2. Select Blueprints

3. Click the **Create blueprint** button.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-9.55.png?w=595 "Screenshot 2026-12-11 at 9.55.png")

4. You should see an unconfigured Blueprint. Click where it says **Untitled blueprint** and provide a name.

For this example, I’m using **Google Chrome Deployment**.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-9.56.png?w=595 "Screenshot 2026-12-11 at 9.56.png")

5. Scroll down in the list on the left-hand side of the browser window to locate the **Google Chrome** component.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-9.57.png?w=595 "Screenshot 2026-12-11 at 9.57.png")

6. Click on the **Google Chrome** component and drag the **Google Chrome** component to the **Components in this blueprint** section.

![Google Chrome Drag To Components List.](https://derflounder.wordpress.com/wp-content/uploads/2026/12/google-chrome-drag-to-components-list.gif?w=600&h=375 "Google Chrome Drag To Components List.gif")

7. Once added to the **Components in this blueprint** section, click anywhere on the **Google Chrome** component to open it for editing.

8. At this point, you will see the **Maintenance windows** settings. You can choose one of the following:

* **Immediate**: This will install or update Chrome as soon as a new version is available.
* **Scheduled**: This allows you to define specifically when you want to have Chrome installed or updated.

**Note:** If choosing to use the **Scheduled** option, Chrome will only be installed or updated during the selected time if the following conditions apply:

1. Chrome is being installed on a Mac which does not already have Chrome installed.
2. If there is a newer version of Chrome available for an existing copy of Chrome on the Mac.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-10.03.png?w=595 "Screenshot 2026-12-11 at 10.03.png")

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-10.04.png?w=595 "Screenshot 2026-12-11 at 10.04.png")

For this example, I am choosing the **Immediate** option for the **Maintenance windows** setting.

9. When your choices have been made and verified, click the **Save changes** button.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-10.08.png?w=595 "Screenshot 2026-12-11 at 10.08.png")

10. At this point, you should have a blueprint which has all settings configured but where no target scope has been set. To scope this blueprint, go to the **Scope** section and click the arrow button.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-10.09.png?w=595 "Screenshot 2026-12-11 at 10.09.png")

11. Select a Jamf Pro smart or static group. For this example, I’m selecting a static group named **Google Chrome Deployment Group**.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-10.10.png?w=595 "Screenshot 2026-12-11 at 10.10.png")

12. Once everything has been configured, click the **Deploy** button to deploy the changes to the Macs you want to manage.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-10.10-1.png?w=595 "Screenshot 2026-12-11 at 10.10.png")

Once deployed, the Blueprints screen in Jamf Pro should show the newly-created **Google Chrome Deployment** blueprint as being deployed.

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-10.10-2.png?w=595 "Screenshot 2026-12-11 at 10.10.png")

On your managed devices, you can verify that the new app deployment configuration has been deployed by clicking on the enrollment profile, then scrolling to the bottom.

In the case of this example, you should see a **Device Declarations** section with a listing for **Others**, where the entry is named something similar to this:

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | Configuration Files: com.jamf.alme.deployment.8af466ea-6d18-4f08-9e38-543f02d80078.app.0BC |

[view raw](https://gist.github.com/rtrouton/89f089be0b2c949a4e85f2aa090f537b/raw/fc5c2ac45ad363ba6ec3496398a872a9e0741c71/gistfile1.txt)
[gistfile1.txt](https://gist.github.com/rtrouton/89f089be0b2c949a4e85f2aa090f537b#file-gistfile1-txt)
hosted with ❤ by [GitHub](https://github.com)

![](https://derflounder.wordpress.com/wp-content/uploads/2026/12/screenshot-2026-12-11-at-10.14.png?w=595 "Screenshot 2026-12-11 at 10.14.png")

If you click on the **Others** listing, it should report information similar to the following:

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | Service Type |
|  |  |
|  | com.jamf.alme.deployment.8af466ea-6d18-4f08-9e38-543f02d80078.app.0BC |
|  |  |
|  | Service Path |
|  |  |
|  | /private/var/db/ManagedConfigurationFiles/com.jamf.alme.deployment.8af466ea-6d18-4f08-9e38-543f02d80078.app.0BC |

[view raw](https://gist.github.com/rtrouton/b945c8c860cb387b78575eb3833bcc34/raw/ecdfab96676718a4dc6cdbf37512b9c71d70ccfb...