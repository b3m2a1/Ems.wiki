The Ems package aims to make website creation simple, so it provides a palette that implements most of the functionality one would need along with a single interface function to decrease the number of functions that need to be remembered.

For this basic intro we'll stick to the way the palette works.

Before anything else, we'll need to install the package. The easiest way to do that is via  ```PacletInstall``` :

```mathematica
PacletInstall[
  "Ems",
  "Site"->
    "http://www.wolframcloud.com/objects/b3m2a1.paclets/PacletServer"
  ];
```

Once it's installed we can load open up the palette and get to work:

![basicusage-3740088061827190127](./img/basicusage-3740088061827190127.png)

We'll start by making a new site by clicking on the  ![basicusage-8233183368196562253](./img/basicusage-8233183368196562253.png) button. This will pop up a little dialog:

![basicusage-354312307253383833](./img/basicusage-354312307253383833.png)

Here we give a name to our site for display in the URL. I chose  ```"home"``` . We can also pick a template for the site. I chose to make a blog. As more templates are created more options will become available here.

By clicking on the button part of the site chooser (i.e. the  ```"home"``` displaying part of this:  ![basicusage-5369590129448064](./img/basicusage-5369590129448064.png) ) we can see the current content of the website:

![basicusage-5406588155937713938](./img/basicusage-5406588155937713938.png)

In particular we see a single folder names  ```"content"``` and a file called  ```"SiteConfig.wl"``` . The former is where we'll put everything we make for the site and the latter is where we set our site options. We optionally can also have a theme or other folders in here, but for this I use the default theme so we'll leave things as they stand for now.

Next we'll take a look at that  ```"SiteConfig.wl"``` file:

![basicusage-1831628778287139417](./img/basicusage-1831628778287139417.png)

We notice that there are many options to play with. Again we won't really get into this now, but we'll play with it a bit later. First we'll make a new post notebook with the  ![basicusage-6029416157474641811](./img/basicusage-6029416157474641811.png) button.

![basicusage-4954531732783019358](./img/basicusage-4954531732783019358.png)

This is basically a normal notebook, except it has some special styles and special actions attached. For now we'll use it as usual and write some stuff:

![basicusage-5507841992308532675](./img/basicusage-5507841992308532675.png)

When we save the notebook it also saves a .md file which is the Markdown conversion of the notebook content. Ems works with Markdown so this is the true input to the build procedure.

![basicusage-6410570471037710907](./img/basicusage-6410570471037710907.png)

We can also notebook what happened to that plot we made. It automatically gets linked in and stored in the  ```"img"``` folder.

![basicusage-3822637550206369381](./img/basicusage-3822637550206369381.png)

Finally we're ready to build. We can simply press the  ![basicusage-8913835811947710160](./img/basicusage-8913835811947710160.png) button and it will build out the pages and start a local HTTP server so we can see how it looks. We can also play with what is built and how it's built via the panel of check boxes below. After building the new site opens and it looks like this:

![basicusage-7459970704699242899](./img/basicusage-7459970704699242899.png)

The theme we're using also lets us change some stuff in here. We won't get into too many of the details, but we can make some minor changes by adding a banner image and a sidebar. Our new config file will look like this:

![basicusage-607960956146850961](./img/basicusage-607960956146850961.png)

After building again (with  ```"Use Cache"``` unchecked and  ```"Rebuild All"``` checked so the old cached build doesn't get used at all) we get a page that's pretty much the same but has some mild changes:

![basicusage-620247542498148534](./img/basicusage-620247542498148534.png)

And then just for interest's sake we can click through to a few of the other pages:

![basicusage-8674220857044658294](./img/basicusage-8674220857044658294.png)

![basicusage-3631525462006606257](./img/basicusage-3631525462006606257.png)

We can see the code got divided somewhat differently depending on what style cell it originally came from. This is an unavoidable result in the Markdown to XML generation process. We can add syntax coloring via the config file as well, but we'll do that another day.

Finally, we can deploy this to the cloud by just pressing  ![basicusage-5490683774393971308](./img/basicusage-5490683774393971308.png) . The site will open automatically. Note in this the URL is no longer local! As of the time this was written this website was accessible to anyone (I may have removed it in the meantime)

![basicusage-3357076740925816747](./img/basicusage-3357076740925816747.png)

There are customizations and extensions we can apply to every part of this process, but this should be a enough for a very, very basic introduction.