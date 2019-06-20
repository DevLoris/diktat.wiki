> This page explains how to add a new poster in the app.

## Assets

Each poster is composed of:
* The base poster (any width/height ratio)
* The different layers which will appear in AR

### Base poster
In `Resources/Assets.xcassets`:
* Put your base poster in the `AR Resources` folder and set its width to `1`
* Put your base poster in the `Posters` folder and append `__poster` to the resource name

### Image layers
In `Resources/Assets.xcassets`:
* Create a new folder in the `Layers` folder with se same name as your poster (starting with a capital letter)
* Put all your image layers in this folder
* Prepend your resources name by `[poster_name]_`

### GIFs layers
In `Resources`:
* Create a new folder in the `Gifs` folder with se same name as your poster (starting with a capital letter)
* Put all your GIFs layers in this folder
* Prepend your resources name by `[poster_name]_`

### Videos layers
> Not yet implemented



## Config
The poster config files are hosted with the website of the project. So, you need to clone the website repository.

```shell
$ git clone https://github.com/Hugotgot/diktat-website.git
```
