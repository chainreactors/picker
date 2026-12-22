---
title: curl 2026 unwrapped with graphs
url: https://daniel.haxx.se/blog/2026/12/21/curl-2026-unwrapped-with-graphs/
source: daniel.haxx.se
date: 2026-12-21
fetch_date: 2026-12-22T08:08:46.761922
---

# curl 2026 unwrapped with graphs

[Skip to content](#content)

[![daniel.haxx.se](https://daniel.haxx.se/blog/wp-content/uploads/2024/11/Daniel-blog-header-colonslash-thin.jpg)](https://daniel.haxx.se/blog/)

# [daniel.haxx.se](https://daniel.haxx.se/blog/)

[Search](#search-container)

Primary Menu

* [About](https://daniel.haxx.se/blog/about/)
* [Privacy](https://daniel.haxx.se/blog/privacy-policy/)

Search for:

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/curl-as-doom.jpg)

[cURL and libcurl](https://daniel.haxx.se/blog/category/floss/curl/)

# curl 2026 unwrapped with graphs

[December 21, 2026](https://daniel.haxx.se/blog/2026/12/21/curl-2026-unwrapped-with-graphs/) [Daniel Stenberg](https://daniel.haxx.se/blog/author/daniel/) [1 Comment](https://daniel.haxx.se/blog/2026/12/21/curl-2026-unwrapped-with-graphs/#comments)

*The curl project is about doing network transfers, How hard can that be and how much more work can there really be?*

I get those questions frequently. Turns out it can be quite difficult and that it is a never-ending task.

As we are wrapping up this year, it is yet again an unprecedented year we leave behind. Lots of things happened this year for the first time and many project related records have again been beaten. The same year we celebrated *30 years* as a project.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/cake.jpg)

A 30 years anniversary cake

What better way to reflect over the year and look back than to do it with the help of the many graphs and charts we produce. (Some of the graphs are now several days old and the year has not *quite* ended yet even as I write this.)

## Installations

Figuring out exactly in how many instances curl is installed or running is impossible. Our estimate remains at *some 30 billion installations* and this number is not likely to be able to change much.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-16-18-48-curl-Project-status-dashboard.png)

Number of curl installs over time

Phones, tablets, TVs, cars, printers, game consoles, computer games and almost any other type of device and tool that is internet connected is likely to run curl. Or rather libcurl if we want to be exact.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/curl-runs-in-these-things1.jpg)

curl runs in these things

We know curl has been made to run on these 112 different operating systems.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/curl-coverage12.jpg)

112 operating systems curl has run on

## Releases

Since we updated our release cycle procedure by doing three scheduled release candidates before every release, we have managed well to avoid patch releases. Not the least thanks to Debian’s role in this work.

We previously did patch releases fairly often due to silly regressions we had snuck in, and nobody would notice or report them until after the releases. With this updated process, we do releases with fewer mistakes.

This is a good development. We did 7 releases this year.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-11-15-30-curl-Project-status-dashboard.png)

curl releases per year

The improvement is quite obvious when looking at the interval between releases and how we have not made one of those quick follow-up releases *at all* during 2026.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-16-22-34-curl-Project-status-dashboard.png)

Days between curl releases

## Changes

The changes in the project this year have been less about what changes we did in the source code but much more about what has happened around us and in the world.

We have merged fewer and smaller changes and new features in curl this year primarily because we have been busy with vulnerability reports and bugfixes.

## Better performance

One of the things that we managed to do this year was to finally [introduce a performance test infrastructure](https://daniel.haxx.se/blog/2026/08/14/curl-performance-2/) that provides a lot of graphs and data on how curl runs and behaves in multiple different aspects.

As a direct effect of this, almost every aspect of curl has since been made to run faster and to use less memory. Because it is now highly visible to the developers and we like to see the plots go in the right directions.

## Commit activity

We merged more commits this year than any other previous year in project history.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-21-at-07-56-07-curl-Project-status-dashboard.png)

Commits per year, still 10 days left of 2026…

## Vulnerabilities

We [stopped our bug-bounty](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) in February. During the spring we saw an explosion in vulnerability reports and how they all gradually have become AI assisted.

We took [July off](https://daniel.haxx.se/blog/2026/06/15/curl-summer-of-bliss/) to rest from the intense pressure, but it came with an even higher intensity afterwards and as a result we switch to dealing with LOW and MEDIUM severity vulnerabilities [in public](https://daniel.haxx.se/blog/2026/10/20/do-minor-curl-vulnerabilities-in-the-open/).

The number of vulnerability reports has exploded, and so has the number of confirmed vulnerabilities.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-11-23-54-curl-Project-status-dashboard.png)

vulnerability reports submitted to the curl project

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-11-25-43-curl-Project-status-dashboard.png)

Number of fixed vulnerabilities in the curl project

There is basically no vulnerability report submitted these days that isn’t using AI to some extent.

Luckily for us, they mostly find low severity problems.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-11-27-33-curl-Project-status-dashboard.png)

Vulnerability severity in the curl project

What we and everyone else is curios about, is for how long this new trend of intense and high volume vulnerability findings can keep up.

My theory is that we should be able to detect once we get past the peak of this wave by seeing the average age of reported vulnerabilities to go down. Once most of all the old problems have been found, the idea is that there should only be newer issues to find and report. Therefore, I always keep an eye on our data for this. As you can spot in the chart below, there is an indication that the curves might be heading down recently. Can this really be true?

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-11-30-47-curl-Project-status-dashboard.png)

Average and median age of curl vulnerabilities

## Counter measures

We have two concrete ways to help us to reduce vulnerabilities long term, apart from simply fixing every flaw we find: add more tests and reduce the complexity of existing code.

One way me measure this, is the *number of tests relative the number of lines of product code* we have. It’s a little rough since a single test can be very basic and thin or highly complex and all-covering, but at least it is something.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-13-34-23-curl-Project-status-dashboard.png)

Number of tests per 1,000 lines of code in curl

We keep measuring the calculated complexity of the entire production source code and refactor it along the way to make it easier to read, follow, understand and debug. One way we graph this development is in a chart like below:

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-18-at-13-37-50-curl-Project-status-dashboard.png)

Complexity distribution in curl source code over time

## Bugfixes

A large amount of the reported claimed vulnerabilities are not vulnerabilities but still bugs we need to fix. Modern code scanners powered by AI are vastly ...