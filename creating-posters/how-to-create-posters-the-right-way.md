# How to create Posters for the Trash Guides community

So you want to create Posters for your media library in the one and only MusikMann2000 style. Not to be a bummer or cool down your enthusiasm but there are quite a few things to keep in mind and to make sure before you start creating your very first poster. This is something that everyone who creates posters adhere to and follow to the T so that everyone then can enjoy good quality Posters in their comfy sofa.

## Requirements

To be able to count yourself among the very **stars** who actually make Posters for this lovely community you need to follow these guidelines and rules so that we do not start introducing sub par quality and inconsistent posters into the repository which currently contains over **50 000** posters.

- First off, you need to make sure that you're actually using Trash-Guides recommended naming scheme before going any further. This is to make sure that all your posters have the correct file name. So first off, check out [Sonarr naming scheme](https://trash-guides.info/Sonarr/Sonarr-recommended-naming-scheme/) and [Radarr naming scheme](https://trash-guides.info/Radarr/Radarr-recommended-naming-scheme/) and make sure you use the one associated with **Plex** and **standard**.
- Run daps Renameinatorr by installing [daps](https://github.com/Drazzilb08/daps/wiki#installation) and then running the the script on your **whole** library. This will make sure that your Radarr and Sonarr has the correct filenames which we will use when creating posters later. This may take a very long time depending on your naming scheme being done the right way or not. Whatever you do, do not create a poster before you're sure you have the correct filename or you'll have to redo it when noone can enjoy your hard work due to poster not matching their library.
- Download the latest [poster.psd](https://github.com/Drazzilb08/daps/wiki/assets/poster.psd).
- Install Photoshop as it's the best software for the job.

## Guidelines and Rules

Do not change **ANY** settings or move **ANYTHING** around. Everything is positioned perfectly to keep a cohesive style everyone needs to adhere to. If you start changing the position or size please do **NOT** share these with anyone else as we only want MM2K Style posters. (Oh but I only moved that text 1 px that way? Well it hurts my eyes when I see that poster so PLEASE keep it to yourself)

<details>

<summary>Do not move layers around (every layer is where it is supposed to be, if you think you've found a way to do something better please suggest a change to the `poster.psd` instead so that everyone can verify it before you actually use it)</summary>

![!Do not change any positions](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/do-not-change-any-positions.png)

</details>

<details>

<summary>Remove **ALL** text from the poster you're using as a background before adding it to your poster layer inside poster.psd</summary>

![!Remove all text from posters](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/remove-all-text-from-posters-before.png)

</details>

<details>

<summary>**ALWAYS** use ALL CAPS when adding text to the poster (unless you're 100% sure of what you're doing, cuz there are exceptions but we'd rather have ALL CAPS then a wrong use of non capitalized text)</summary>

![!Always use all capitals](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/always-use-all-capitals.png)

</details>

<details>

<summary>Posters must always be saved with the default White Border. If you want to use a different border, use border-replacerr</summary>

![!Always user default border](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/always-use-default-border.png)

</details>

<details>

<summary>Make sure the poster background you're using is positioned at X = 0 Y = 0 and that it is 1000 px wide and 1500 px in height</summary>

![!Correct properties of a poster](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/properties-showing-dimensions-of-poster.png)

</details>

<details>

<summary>TV Shows should always have all season posters. However it is totally fine to use the same poster background for all seasons and only changing the relevant season number.</summary>

![!Always create all season posters](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/all-seasons.png)

</details>

<details>

<summary>Recommended to use AI Generative Fill features if you need to remove the text from a poster you find on the Internet</summary>

![!AI generative tool](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/ai-generative-tool.png)

</details>

<details>

<summary>ALWAYS save final poster product as .jpg (that's jpg and NOT JPG / JPEG) with highest quality (7 on PS)</summary>

![!File settings](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/file-settings.png)

</details>

<details>

<summary>Releases that only need one line MUST use the "MIDDLE BOTTOM" layer in the poster.psd template file</summary>

![!Middle bottom](https://github.com/Drazzilb08/daps/wiki/images/creating-posters/middle-bottom.png)

</details>

## Creating a Poster

1. Find the media you want to add a poster to in Radarr / Sonarr (if it's not a Collection) and copy the filename. Found by navigation to the media and checking the `path` which looks something like this: `/data/media/movies/Accident Man (2018) {imdb-tt6237612}` and in this case the filename is `Accident Man (2018)`
1. Go find the background media to base your Poster on. For example [The Movie DB](https://www.themoviedb.org/) where you would then search for: `Accident Man` and find **Media** -> **Posters** and download the one you want to use.
1. Open the newly downloaded background/poster media and remove ALL text using Photoshops AI tool by using the rectangular select tool and placing it above what you want removed and then pressing generate. Generate until you're satisfied with the result.
1. Once you're happy with your background for the Poster you open up `poster.psd` and select the layer which says poster. Then you drag your newly created background onto Photoshop and it should now be added as a layer under posters.
1. Time to fill out the necessary text. Use the correct layer group based on the content you're creating. Then **ALWAYS** use the MAIN one and try to add the content as nicely as possible to fit around the main one.
1. After you're done with this you want to export this poster to your Google Drive folder where you stash all your posters, but before you do PLEASE read through the next part to get the naming right.

## Naming your Poster

Finally! You've done all that hard work, followed all the rules and guidelines, and you're now ready to create your very first poster. Which leads to how do you name that beautiful piece of art? Well it depends, like so many things in life ;)

These are general guide lines. However, to truly make everything work ensure you're naming things as if they were downloaded from [TPDB](https://theposterdb.com). This is to ensure that poster_renamer's priority system works properly.

If you have questions please feel free to ask, but what is recommended is to simply go to TPDB and download somebody else's work and see how the file is named. Take that name and use that for the name of your file.

In instances where there aren't any downloads available on TPDB the next best would be to actually upload the poster to TPDB (gross I know) and download it and there is your properly named poster.

## Tips and Trix

- Sometimes you need to reposition the image due to it not matching up. For example you have a lot going on at the bottom to mid level then I'd suggest you take out the crop tool, select ratio 2:3 and move the image up so that the actual content is better aligned and then press generate to once again let the AI generate a fill for the empty area at the bottom.
- One trick I frequently use when posters have a lot wasted space at the top is use generative fill to extend the bottom and then crop the wasted top space out. That way you don't have to crop the sides.
- When you have a large amount of text in the middle and the AI is not able to generate something nice it is sometimes helpful to try and replace the text in smaller bits to give the AI some help.
- Looking for season posters and notice TheMovieDB has them? Well get them by opening a show on tmdb -> go to overview -> seasons
  right click on the season poster -> open image in new tab
  Now, the URL will have this `/w130_and_h195_bestv2/` in it. replace it with `original`
- There are free, online web-based photoshop alternatives such as "photopea". If you use Photopea, be sure to enable "local fonts" or the font will not look exactly right.
