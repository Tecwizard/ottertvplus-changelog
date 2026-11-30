---
title: September Update 2026
date: 2026-09-03T12:00:00.000-04:00
excerpt: New movies and some quality of life updates for certain movies...
tags:
  - Update
  - New Movies
image:
---

## A few meaningful updates...

### Movies with multiple versions are now combined as a single entry for easier browsing.

Before this was done using a plugin which hasn't been updated in quite some time. Now Jellyfin supports this natively though file naming conventions.

For anyone curious how it works:
Media is stored on the server in seperate folders with the title of the movie/show and the year it was released. (Example: `Lethal Weapon (1987)`)

Within each folder, different versions of the movie (such as director's cuts or extended editions) are stored as separate files. For Jellyfin to recognize the different versions, we have to name each version appropriately.

Here is what the file structure looks like:

```
/Movies
└── Lethal Weapon (1987)
    ├── Lethal Weapon (1987) - Theatrical Release.mp4
    └── Lethal Weapon (1987) - Director's Cut.mkv
```

With this setup, Jellyfin will automatically recognize these as different versions of the same movie and combine them under a single entry in the library. It uses anything after the hyphen to name each version.

![Image of the Lethal Weapon films on the user interface](/uploads/LW_Demo_1.png)

As such the following movies have been updated to fit the naming convention described above:

- Lethal Weapon (1987)
- Lethal Weapon 2 (1989)
- Lethal Weapon 3 (1992)

When you click on a movie with multiple versions, you will see a new dropdown option that will allow you to select which version you want to watch.

![Image of the new dropdown option](/uploads/LW_Demo_2.png)
![Dropdown showing multiple versions of a movie](/uploads/LW_Demo_3.png)

### New Movies

As for new additions, the following movies have been added for your viewing pleasure:
- Rounders (1998)
- Last Holiday (2006)
- The Help (2011)
- The Last Witch Hunter (2015)
- The Long Walk Home (1990)

### Planned Additions

Below is the updated list of planned additions, however I have removed the timelines as I plan on upgrading the storage capacity first before adding more movies.

Planned Additions:

Movies:
 - Top Gun (4K UHD Upgrade)
 - Top Gun Maverick (4K UHD Upgrade)
 - The Kingsman Trilogy:
   - Kingsman: The Secret Service
   - Kingsman: The Golden Circle
   - The King's Man
 - Bad Boys: Ride or Die
 - Elf (4K UHD)
 - Jingle All The Way
 - The Last Action Hero
 - The Backrooms
 - Coyote vs. Acme *(This doesn't release until Mid-November)*

Shows:
 - Constantine
 - Gravity Falls
 - Parks and Recreation
 - The Office

As always, if you have any requests for movies, shows, or animes, just search for it and open a request!

![Instructions for Requesting Content](/uploads/How_to_Request.png)