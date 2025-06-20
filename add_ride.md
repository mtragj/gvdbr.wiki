# Add a ride to the web site
## Pre-requisites
1. Download the image file that will be the thumbnail and headline image
2. Note the file name and location, E.G. `~/Downloads/ride_image.png`

## Resize the image
We need the image to be certain dimensions to format on the web site correctly to do that we're going to resize it for a thumbnail and title image while maintaing the aspect ratio to avoid distorting the image.

### Using a free web site tool
1. Navigate to [Adobe Express Photo Resizer](https://www.adobe.com/express/feature/image/resize)
2. Click *Upload your photo*
3. Browse to and select your photo from the pre-reqs
4. In the *Width* box type `1024`
5. Don't edit the *Height*
6. Click *Download*
7. Image will download as `Adobe Express - file.png`
8. Click *Reset*
9. In the *Width* box type `271`
10. Click *Download*
11. Image will download as `Adobe Express - file (1)`

## Move and add the images
Hop in your shell and cd to the base of the `gvdbr` git repo.
1. `cp ~/Downloads/Adobe\ Express\ -\ file.png images/descriptive_name_1024_actual_height.png`
2. `cp ~/Downloads/Adobe\ Express\ -\ file\ \(1\).png images/descriptive_name_271_actual_height.png`

## Create the ride file
In your shell cd to the base of the `gvdbr` git repo.
1. `cp -p _internal/templates/ride.md _posts/rides/2025-10-25-trail-ride-short_name.md`
    1. The date prefix on the file name is important.
1. open the file in your editor
1. Add the `descriptive_name_1024_actual_height.png` file name as the value for both `homepage` and `title` under the `image` section.
1. Add the `descriptive_name_271_actual_height.png` file name as the value for `thumb` under the `image` section.
1. Edit the rest of the fields to be accurate for the ride you are planning.
1. Add one of the following to the list under `categories` near the top.
    1. `- north_desert`
    1. `- rabbit_valley`
    1. `- bangs_canyon`
1. the only other value for the `categories` list should be `- rides`
1. Save the file

## Push up the new ride
1. cd to the base of the `gvdbr` git repo
1. `git checkout -b minor/new_ride_name`
1. `git add -A`
1. `git commit -m 'added new_ride_name`
1. `git push -u origin minor/new_ride_name`
1. `gh pr create -f`
1. Share the resulting PR link with the Team!