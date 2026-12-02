---
title: Disk Utility needs loving care and attention
url: https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/
source: Instapaper: Unread
date: 2026-12-01
fetch_date: 2026-12-02T23:31:51.498796
---

# Disk Utility needs loving care and attention

[Skip to content](#content)

[![](https://eclecticlight.co/wp-content/uploads/2015/01/eclecticlightlogo-e1421784280911.png?w=103)](https://eclecticlight.co/)

# [The Eclectic Light Company](https://eclecticlight.co/)

Macs & painting – 🦉 No AI content

##### Main navigation

Menu

* [Downloads](https://eclecticlight.co/downloads/)
* [Freeware](https://eclecticlight.co/free-software-menu/)
* [All Macs](https://eclecticlight.co/mac-problem-solving-2-2/)
* [M1-M5 Macs](https://eclecticlight.co/m1-macs-2/)
* [Troubleshooting](https://eclecticlight.co/mac-troubleshooting-summary/)
* [Painting](https://eclecticlight.co/painting-topics-2-2/)
* [Mac Front Page](https://eclecticlight.co/category/macs/)

[hoakley](https://eclecticlight.co/author/hoakley/)
[November 28, 2026](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/)
[Macs](https://eclecticlight.co/category/macs/), [Technology](https://eclecticlight.co/category/technology/)

# Disk Utility needs loving care and attention

Disk Utility is one of the few utilities bundled in the first public beta release of Mac OS X in 2000 to have survived right the way through to Golden Gate. It provides a suite of essential tools for working with storage of different kinds to format it, divide it into volumes, check and maintain them. Despite being used by almost everyone who runs a Mac, apart from the few who prefer mind-bending with its command tool equivalent `diskutil`, it has often appeared to be Apple’s most unloved app.

Many versions of Disk Utility seem to have suffered from some bug or other, occasionally bad enough to make us throw our hands up in horror.

![diskutilsierra01](https://eclecticlight.co/wp-content/uploads/2017/10/diskutilsierra01.png?w=940)

Sierra’s version of Disk Utility, even in 10.12.6, its last release, was prone to throw an error the first time you tried some actions, such as formatting a USB memory stick. When you repeated the same action, Disk Utility suddenly discovered that it could perform it without error after all.

High Sierra’s Disk Utility version 17.0 was the first to include support for Apple’s new file system, APFS.

![diskutilhs01](https://eclecticlight.co/wp-content/uploads/2017/10/diskutilhs01.png?w=940)

This turned out to be a work in progress. Sometimes you could coax it into doing tasks by selecting the drive in the list at the left, unmounting it using that command in the File menu, then trying the task again.

![firstaid04](https://eclecticlight.co/wp-content/uploads/2021/02/firstaid04.jpg?w=940)

Failure to unmount volumes continued to plague many of Disk Utility’s basic tasks until relatively recently, but has finally become sporadic rather than persistent.

No sooner does it lose one problem than another emerges, as Disk Utility has become one of the casualties of Golden Gate’s enhanced Sidecar and new touchscreen support. This time it affects the creation of disk images most.

If your Mac is running macOS Golden Gate 27.2 or 27.2.1 and has a trackpad, built in or external, try this.

Open Disk Utility and use its File / New Image / Blank Image menu command to drop down a sheet in which you configure that new disk image. Click in its **Size** text box, and edit its contents to read `50 GB` or similar. Then set the **Image Format** menu to an option such as `Apple Sparse Image (ASIF)`.

[![](https://eclecticlight.co/wp-content/uploads/2026/11/diskutil81.jpg)](https://eclecticlight.co/wp-content/uploads/2026/11/diskutil81.jpg)

As you’ll see, the **Size** is changed back to its default of 100 MB, and now you’re unable to select anything using your trackpad and pointer. Disk Utility has locked you out as punishment for wanting a size other than its default.

One way to unlock that sheet is to change the item in focus by pressing the Tab key, possibly more than once. If you don’t do that, but in frustration click on the **Cancel** button, you’ll only have to repeat the process all over again.

The first bug here, which reverted the Size set to its default of 100 MB, is longstanding and has caught me out on numerous occasions. However, it has been exacerbated by the trackpad lockout, which seems to have been introduced in Golden Gate 27.2, although there was no change in Disk Utility’s version (22.7) or build number (2604) from that in 27.0. If it’s any consolation, it looks as if the lockout will be fixed in 27.3, but that still changes the Size set whenever you’re not looking.

Please, Apple, I know Disk Utility isn’t AI, and is far from being glamorous, but could someone please take it under their wing, and give it the loving care and attention it deserves? Meanwhile, if you do want to create disk images and retain your sanity, Michael Tsai puts his life and soul into [DropDMG](https://c-command.com/dropdmg/), and it shows.

### Share this:

* [Share on X (Opens in new window)
  X](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?share=twitter)
* [Share on Facebook (Opens in new window)
  Facebook](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?share=facebook)
* [Share on Reddit (Opens in new window)
  Reddit](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?share=reddit)
* [Share on Pinterest (Opens in new window)
  Pinterest](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?share=pinterest)
* [Share on Threads (Opens in new window)
  Threads](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?share=threads)
* [Share on Mastodon (Opens in new window)
  Mastodon](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?share=mastodon)
* [Share on Bluesky (Opens in new window)
  Bluesky](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?share=bluesky)
* Email a link to a friend (Opens in new window)
  Email
* [Print (Opens in new window)
  Print](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/#print?share=print)

Like Loading...

### *Related*

Posted in [Macs](https://eclecticlight.co/category/macs/), [Technology](https://eclecticlight.co/category/technology/) and tagged [bug](https://eclecticlight.co/tag/bug/), [Disk Utility](https://eclecticlight.co/tag/disk-utility/), [DropDMG](https://eclecticlight.co/tag/dropdmg/), [Golden Gate](https://eclecticlight.co/tag/golden-gate/), [macOS 27](https://eclecticlight.co/tag/macos-27/). Bookmark the [permalink](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/).

## 27Comments

[Add yours](#reply-title)

1. 1
   ![EcleX's avatar](https://1.gravatar.com/avatar/a6d54e9182f7d897e95acb5d3a80ff3e906778739160d11135eb257ea3f2a7bd?s=96&d=identicon&r=G)

   EcleX
   [on November 28, 2026 at 9:08 am](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/#comment-118061)

   [Reply](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?replytocom=118061#respond)

   Thanks for the interesting article. Hopefully, Apple will listen.

   [Like](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?like_comment=118061&_wpnonce=b57960feb3)Liked by 1 person
2. 2
   ![André Luiz's avatar](https://0.gravatar.com/avatar/cc666d853ada6730239bd5d7f4133acfdb7ba923907fc0d334fd7edb521a52fa?s=96&d=identicon&r=G)

   André Luiz
   [on November 28, 2026 at 10:00 am](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/#comment-118062)

   [Reply](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?replytocom=118062#respond)

   i miss apple disk first aid…

   [Like](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/?like_comment=118062&_wpnonce=ee17cc1d24)Liked by 2 people

   * 3
     ![joethewalrus's avatar](https://1.gravatar.com/avatar/d58afcd589f06898f74c537d15...