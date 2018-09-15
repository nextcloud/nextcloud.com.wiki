# how to do a press release
Besides the whole PR side, we have to create a press release on our website. You can find those linked on [nextcloud.com/press](https://nextcloud.com/press) and they have a URL like `nextcloud.com/press/pr20180523`.

1. Create a branch :1st_place_medal: 
1. Look in the repo for a page like `page-pr20180917.php` copy it to a new file and name it, similarly, `page-pr`$DATE`.php`
1. Fill it in a similar way to the old one with your press release
1. Edit base.php, scroll to the list of pr pages and add the new one in the same way.
1. Create a page `pr`$DATE on wordpress, with press as parent and locally test the page
1. Edit `page-press.php` and add the new page on top like the other ones. Test!
1. When all is done, commit the files, push the branch.
1. Create the page on nextcloud.com wordpress same way
1. On release day, merge & deploy the branch and the page is there.