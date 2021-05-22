Custom themes are welcome in this git!

# Files

There are two areas to pay attention to when creating a new theme. For this example we'll assume `example` is the desired name of the new theme.

Firstly you need `public/css/example.css` which is the entirety of CSS rules for any theme.
Secondly you need `public/img/example/...` which is a collection of icons to be used while in this theme.

## Easy mode (scss & tweaks)

The easiest way, if one is mostly happy with the basics already in rebuttal themes, is to import the current files in `public/css/include` and apply any necessary changes after, allowing your theme to easily adapt to any new changes.

## Hard mode

Naturally keeping the basic rebuttal layout includes may severely limit your creative streak. While an exhaustive list of classes & ways the app is laid out does not exist yet the `public/index.html` file covers a fairly large section of the app and any requests for clarification or support are very welcome in our [issues section](https://github.com/trigg/Rebuttal/issues). 