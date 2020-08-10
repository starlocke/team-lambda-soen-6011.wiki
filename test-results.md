## dynamic pages

| description                                                                                           	| result 	|
|-------------------------------------------------------------------------------------------------------	|--------	|
| after adding or removing a .md file will not break the site                                           	| pass       	|
| after adding or removing a .md file, the index page will update accordingly                           	| pass       	|
| after adding or removing a .md file, the category page will update accordingly                        	| pass       	|
| after adding or removing a .md file, the author page will update accordingly                          	| pass       	|
| after removing a .md file, its url will navigate to 404 page                                          	| fail       	|
| the website will appear in google search with keyword "sestopia"                                      	| pass   	|
| after adding or removing a category in a .md file, the index and category page will update accordingly 	| pass       	|
| after removing a category, its url will navigate to 404 page                                          	| pass       	|
| after removing an author, its url will navigate to 404 page                                           	| fail       	|
| after adding, removing or editing a header in .md, table of contents will update accordingly          	| pass       	|

## search engine

| description                                                              	| result 	|
|--------------------------------------------------------------------------	|--------	|
| search engine is case insensitive                                        	| pass       	|
| users can search articles by author's name                                	| pass       	|
| users can search articles by title                                       	| pass       	|
| users can search articles by classification of skill                        	| pass       	|
| users can search articles by its partial content                             	| pass       	|
| search results should update every time user changes input                  	| pass       	|
| users are notified "no results found" when search engine returns empty results | pass       	|
| whitespaces are allowed as separator of different keywords                    | pass       	|
## cross-browser and cross-device

| browser/device    	| result 	|
|-------------------	|--------	|
| chrome            	| pass   	|
| safari            	| pass   	|
| Firefox           	|        	|
| IE                  	|        	|
| Edge                 	|        	|
| iPhone 5/SE       	| pass       	|
| iPhone 6/7/8      	| pass       	|
| iPhone 6/7/8 plus 	| pass       	|
| iPhone X          	| pass       	|
| iPad              	| pass       	|
| iPad pro          	| pass       	|
| Pixel 2           	| pass       	|
| Pixel 2 XL          	| pass       	|
| Galaxy S5          	| pass       	|
| Galaxy fold          	| pass       	|
| Surface duo          	| pass       	|


## snapshot testing

* snapshot taken on commit c69b679cd26eedf725344f4b269d2578e363de4e
* lastest test on commit c69b679cd26eedf725344f4b269d2578e363de4e

| page/component 	| result 	|
|----------------	|--------	|
| index page     	| pass   	|
| category page  	| pass   	|
| author page    	| pass   	|
| 404 page       	| pass   	|

## lint