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
## content

The `content` directory stored all the PPME Den Haag website pages (markdown documents) separated on the base languages: `english`, `indonesia` and `nederland`.

![image](https://user-images.githubusercontent.com/101281822/163825747-4be73de8-ac56-4dcd-8c8d-3b41dc386ca0.png)

Under each language directory, there will be multiple subdirectories such as `dakwah`, `ibadah`, `event`, `blog` and few others.
These are the **main content directories**. For example, whenever we want to add new events, we will then need to create markdown file(s) in the [nederland/event](https://github.com/r0stiars0/ppmedenhaag-website/tree/main/content/nederland/event) directory.

Please note that you should create the equivalent content in 3 language directories so that the pages can be accessed in all 3 languages.
If certain markdown files are not present in the language directory, then the language option menu will not display the translated page.


## data

`data` directory also contain multilingual directories and stored data relevant to the website. Content stored in `data` directory usually are short paragraph content, or specific values that could be shared across multiple pages or not big enough to be stored in dedicated pages.
Within each language subdirectory, you can find `homepage.yml`  that contain information such as vision_mission or cta (Call to Action)

```yaml
########################## Call to action ############################
cta:
  enable : true
  subtitle : ""
  ##title : "Join PPME Den Haag"
  title : "⏰Prayer Schedule 2022 (Den Haag)"
  button:
    enable : true
    #label : "Membership"
    label : "Download Here"
    #link : "about/about-1/"
    link : "forms/schedule-sholat-den-haag-2022.pdf"
```

## i18n (Internationalization)

This directory contains `en.yaml`, `id.yaml`, `nl.yaml` files that determines language translations for words used throughout the website. Example of Indonesian translation of `subject_feedback` [id.yaml](https://github.com/r0stiars0/ppmedenhaag-website/blob/main/i18n/id.yaml) is:
```yaml
- id: subject_feedback
  translation: Masukan untuk PPME Den Haag
```

## Layouts

Layout directory contains the structure of how the pages will appear. The layout of event pages will be different than blog pages, etc.
We would only need to modify files in this directory if we want to modify the appearance, layout or structure of the pages.
More information of how to handle Hugo Layout and themes available in [Hugo Documentation](https://gohugo.io/templates/)
