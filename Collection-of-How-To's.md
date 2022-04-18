# How to disable page(s)
In case page(s) need to be disabled or removed from the main website, you can either set the markdown files to draft, or delete the files.
Before performing the action to disable, you will need to find which files to modify/delete.

## Create a new branch
Before you take any action, it is recommended to create a new Git branch. This will allow others to preview the changes later on from Netlify.

## Find the file(s)
If you want to disable, for example, the page of https://www.ppmedenhaag.nl/event/event-6/, then you will need to go to the `content/nederland/event` directory, and find the `event-6.md` file.

## Modify the file(s)
There are two options to disable pages. Either set the metadata to draft, or completely delete the file(s).

### Option 1: Set to Draft

Once you find the file, modify the line that stated `draft: false` and change it to `draft: true`.
By setting the metadata `draft` to true, Hugo will know that the file is still in draft and will not be shown in the final website.

### Option 2: Delete the file
This is an alternative which is possible but not recommended. Only do so if you are sure you no longer need the page in the future.
By deleting the file, Hugo will obviously remove any references from the final website. 

## Publish the changes
Commit the change, push the changes of this branch to GitHub repository, then create pull request.<br/>
Few seconds after the pull request is submitted, you and other devs should be able to preview the changes in Netlify.
Once changes is verified, you or other devs can merge the changes and trigger Netlify to rebuild the main website.