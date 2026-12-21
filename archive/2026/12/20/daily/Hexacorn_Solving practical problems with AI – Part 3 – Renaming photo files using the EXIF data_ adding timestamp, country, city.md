---
title: Solving practical problems with AI – Part 3 – Renaming photo files using the EXIF data: adding timestamp, country, city
url: https://www.hexacorn.com/blog/2026/12/20/solving-practical-problems-with-ai-part-3-renaming-photo-files-using-the-exif-data-adding-timestamp-country-city/
source: Hexacorn
date: 2026-12-20
fetch_date: 2026-12-21T08:01:59.401794
---

# Solving practical problems with AI – Part 3 – Renaming photo files using the EXIF data: adding timestamp, country, city

[Skip to primary content](#content)

# [Hexacorn](https://www.hexacorn.com/blog/)

## Hexacorn

Search

### Main menu

* [Home](https://www.hexacorn.com/)
* [Services](https://www.hexacorn.com/services.html)
* [Products & Freebies](https://www.hexacorn.com/products_and_freebies.html)
* [Case Studies](https://www.hexacorn.com/case_studies.html)
* [Contact Us](https://www.hexacorn.com/contact.html)

### Post navigation

[← Previous](https://www.hexacorn.com/blog/2026/12/05/anti-ai-tricks-part-4/)

# Solving practical problems with AI – Part 3 – Renaming photo files using the EXIF data: adding timestamp, country, city

Posted on [2026-12-20](https://www.hexacorn.com/blog/2026/12/20/solving-practical-problems-with-ai-part-3-renaming-photo-files-using-the-exif-data-adding-timestamp-country-city/ "12:59 am")  by  [adam](https://www.hexacorn.com/blog/author/adam/ "View all posts by adam")

My wife and I love traveling, so it’s only natural that we take a lot of photos. In practical terms, we are talking ~200K media files created over last 2 decades using different devices: Apple and Samsung phones, professional and semi-professional digital cameras of various brands, and other gadgets serving the needs of modern digital photography…

The problem is, we don’t have a good way to name and sort these photos. The core of the problem is that most of photo-taking devices save photos to files that rely on some truly dumb file naming conventions like ‘img<counter>.jpg’. ‘img\_<counter>.jpg’, ‘DSCN<counter>.JPG’, and similar.

I can assure you that 200K+ files, named following these conventions, and with the ‘counter’ variable all over the place (often restarting from 0), makes for a very confusing data set.

A few years ago I came up with an idea to address this problem: write a python script that recursively enumerates all the directories storing all the photos we have ever taken, then it reads media files’ [EXIF data](https://en.wikipedia.org/wiki/Exif), extracts their timestamps, as well as latitude and longitude coordinates if they are present, then uses the latter to find the country and city where the photo was taken, and then renames the file at hand to something like this:

```
YYYY-MM-DD_<country>_<city>_<original_filename>.<original_file_extension>
```

Sadly, despite bookmarking many Stack Overflow posts related to this topic over the years, I never got to write it.

Until recently, when I decided to vibe-code it…

**Prompt #1:**

```
write a python script that recursively enumerates all image files in the directory, recognizes jpeg files, extracts exif info and uses exif timestamp and geolocation information to build a new file name that consist of: - yyyy-MM-dd_hh-mm-ss_ - built from the timestamp - country_ - name of the country that exif geolocation information points to - city_ - the closest city that exif geolocation information points to - old file name if any of the components are unknown, use the word 'unknown'. The script then renames the file to a new file name.
```

The resulting script was not too bad, but it relied on OpenStreetMap’s Nominatim online service to reverse-geocode GPS coordinates.

So I tried again:

**Prompt #2:**

```
write a python script that recursively enumerates all image files in the directory, recognizes jpeg files, extracts exif info and uses exif timestamp and geolocation information to build a new file name that consist of:
- yyyy-MM-dd_hh-mm-ss_ - built from the timestamp
- country_ - name of the country that exif geolocation information points to
- city_ - the closest city that exif geolocation information points to
- old file name
if any of the components are unknown, use the word 'unknown'.
The script then renames the file to a new file name.
Do not use online resources for converting geolocation information to country/city.
```

The resulting script is using the offline GeoNames database:

* cities500.zip – cities with populations over 500.
* countryInfo.txt – country names and ISO codes.

When I tested it against a few randomly chosen media files in my collection, I quickly realized that the script misses a lot of modern media files – you see, the JPEG files are kinda passé and many photos today are saved using file formats like HEIC and MPO…

**Prompt #3:**

```
write a python script that recursively enumerates all image files in the directory, recognizes image files that include exif data (e.g. jpeg, heic, mpo), extracts exif info and uses exif timestamp and geolocation information to build a new file name that consist of:
- yyyy-MM-dd_hh-mm-ss_ - built from the timestamp
- country_ - name of the country that exif geolocation information points to
- city_ - the closest city that exif geolocation information points to
- old file name
if any of the components are unknown, use the word 'unknown'.
The script then renames the file to a new file name.
Do not use online resources for converting geolocation information to country/city.
```

This version of the script is pretty decent and works well against my small test bed.

However…

When I ran it against my whole 200K files media library I quickly noticed a few new deficiencies…

* Non-English file names

The script doesn’t handle non-English file names well and I had to manually add code handling UnicodeEncodeError exception.

* The script still misses a lot of file types/formats

There are many media formats that the script doesn’t handle yet: for instance, I got RAF, DNG and CR2 files in my collection and they are not being ‘seen’ by the script at all. Also, a natural consequence of this discovery is me going down the rabbit hole to find out what other proprietary media formats exist out there that the script is missing…

With a help of AI I came up with this list:

* DNG – Digital Negative files
* RAF – Fuji Raw files
* ARW – Sony Alpha Raw files
* SRF – Sony Raw Format files
* SR2 – Sony Raw 2 files
* NEF – Nikon Electronic Format files
* CRW – Canon Raw
* CR2 – Canon Raw Version 2
* CR3 – Canon Raw Version 3
* ORF – Olympus RAW Format
* RAW – Panasonic
* RW2 – Panasonic
* PEF – Pentax Electronic Format
* DNG – Leica
* RWL – Leica
* X3F – SIgma
* 3FR – Hasselblad
* FFF – Hasselblad (Phocus)
* IIQ – Phase One
* EIP – Phase One
* MEF – Mamiya
* MFW – Mamiya
* MOS – Leaf
* ARI – ARRI
* R3D – RED
* DCR – Kodak
* KDC – Kodak
* K25 – Kodak
* KC2 – Kodak
* MRW – Minolta
* MDC – Minolta
* SRW – Samsung
* ERF – Epson
* BAY – Casio
* GPR – GoPro
* CXI – FMAT

… and it’s healthy to assume the list is not complete.

**Conclusion**

What at first looked like a simple vibe-coding exercise is now taking me on a tour covering many media formats I never heard of. And I am loving it. I am actively extracting a didactic value from AI memory palace and building a photo-renaming tool so comprehensive in nature that I never thought was even possible, let alone necessary.

BUT where is the final script, you may ask…

Well, now that you know how to vibe-code your own, it’s in your AI console…

This entry was posted in [AI/ML](https://www.hexacorn.com/blog/category/ai-ml/), [Software Releases](https://www.hexacorn.com/blog/category/software-releases/) by [adam](https://www.hexacorn.com/blog/author/adam/). Bookmark the [permalink](https://www.hexacorn.com/blog/2026/12/20/solving-practical-problems-with-ai-part-3-renaming-photo-files-using-the-exif-data-adding-timestamp-country-city/ "Permalink to Solving practical problems with AI – Part 3 – Renaming photo files using the EXIF data: adding timestamp, country, city").

[Privacy Policy](https://www.hexacorn.com/blog/privacy-policy/) [Proudly powered by WordPress](https://wordpress.org/ "Semantic Personal Publishing Platform")