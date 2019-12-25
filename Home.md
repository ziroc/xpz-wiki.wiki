Welcome to the xpz-wiki wiki!

TODO:
* Add _damageAlter_ (see riot grenade)
* Add building info
* Add possibility to upload save file, load more data from it.
* get research from all bases
* Add armor effectiveness
* Add table/s with researched weapons for comparison

### Useful heroku commands:

* deploy  
```heroku deploy:jar xpz-wiki-0.0.1-SNAPSHOT.jar --app xpz-wiki -i Piratez.rul;en-US.yml```
* check the logs:  
```heroku logs -a xpz-wiki -n 200 -t```
* if the deploy fails:  
```heroku buildpacks:clear```
* to login in the deployed  
```heroku run bash -a xpz-wiki```