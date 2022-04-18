# Structure of PPME Den Haag Website

There are multipel directories within ppmedenhaag-website. The main directories and its functions are described below.

## config/_default

the `config/_default` directory stored the main configurations for ppmedenhaag-website. 


### config.toml
The main file [config.toml](https://github.com/r0stiars0/ppmedenhaag-website/blob/main/config/_default/config.toml) defines parameters like website title, summary, address, email and other parameter that will be used in the website content.

### languages.toml
PPME Den Haag website provided 3 different language options, English, Indonesian and Nederland. Each of the language are defined in the [languages.toml](https://github.com/r0stiars0/ppmedenhaag-website/blob/main/config/_default/languages.toml). Example of such config:
```toml
[nl]
    languageName = "NL"
    languageCode = "nl"
    contentDir = "content/nederland"
    weight = 1
```
Note that the `contentDir` points to the location of the content in Dutch language.

### menus.[en|id|nl].toml

This are important files that defines the top level menu in 3 different languages
* [English](https://github.com/r0stiars0/ppmedenhaag-website/blob/main/config/_default/menus.en.toml)
* [Indonesian](https://github.com/r0stiars0/ppmedenhaag-website/blob/main/config/_default/menus.id.toml)
* [Dutch](https://github.com/r0stiars0/ppmedenhaag-website/blob/main/config/_default/menus.nl.toml)

Each of the menu will have `name`, `parent` menu, the target `url` and the `weight` (relative importance/order of the data), such as:

```toml
[[main]]
name = "Kelahiran"
parent  = "Ibadah"
url = "ibadah/ibadah-2"
weight = 4
```
## Content

Within the ppmedenhaag-website, there is a directory called content. The `content` directory have 3 subdirectories that will store contents related to 3 different languages: `english`, `indonesia` and `nederland`.

![image](https://user-images.githubusercontent.com/101281822/163825747-4be73de8-ac56-4dcd-8c8d-3b41dc386ca0.png)

## Data

## Internalization (i18n) or Multi Lingual

## Layouts
