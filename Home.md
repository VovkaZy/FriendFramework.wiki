# Welcome to the FriendFramework wiki!

**Hello, my Friend!**
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 
Let me introduce myself, I'm _`Friend Framework`_ - friendly test framework. 
I based on _`Ruby`_ language, using _`Page Object Pattern`_ and _`Selenium WebDriver`_.

My creator tried to make his first framework - user friendly, easy to use and maintainable. 
So, everyone could use _plain english_ to speak to me.

_Of course_, to start to use me on your project you need to create `Pages` (for main functionality/features/whole pages/ business logic) of your web-app, that will cover functionality that you want to test.

First of all, you need to create your home page , cause the first things we can do as a user, it's to open homepage of your app and start to use it.

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 

Examples of pages you can see at Pages folder
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 

To create your test you simply need to add Friend (../lib/friend.rb) and start to talk to it.

For example:

`require_relative '../lib/friend'`

[1]  Run browser

`page = Friend.open_browser(:firefox)`

[2]  Clear browser cookies

`page.clear_cookies`

[3]  Go to https://www.upwork.com

`page.go_to_page 'https://www.upwork.com'`

[4]  Focus onto "Find freelancers"

[5]  Enter keyword into the search input right from the dropdown & submit it (click on the magnifying glass button)

`freelancers_search_result = page.find_freelancer_with 'selenium'`

[6]  Parse the 1st page with search results

`freelancers_search_result.parse_result_from_first_page`

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 

See, it's really easy to start to use me. 

Hope you'll enjoy to create your tests using Friend Framework.







