<a href="https://openbazaar.org"><img src="http://i.imgur.com/D98Rh5A.png" width="100px" /></a>

**Page**  
ob://`@handle|GUID`  
ob://`@handle|GUID`/about      
ob://`@handle|GUID`/followers  
ob://`@handle|GUID`/following  
ob://`@handle|GUID`/reputation  

**Store**  
ob://`@handle|GUID`/store  
ob://`@handle|GUID`/store/`slug` (listing modal)

_(from Rob => In the designs, for a listing you have @themes/listing/\<slug\>. I think it might be safer to stick to that or possibly to @themes/store/listing/\<slug\>. Otherwise, if we ever wanted to have any other store based link, we wouldn't be able to. For example, we couldn't do @themes/store/category/shoes because there's an edge case that someone has a listing with a slug of 'category' (it would be weird, but possible)_

**Channel**  
ob://`@handle|GUID`/channel  
ob://`@handle|GUID`/channel/`category`  
ob://`@handle|GUID`/channel/`category`/`sub-category`  
ob://`@handle|GUID`/channel/`category-tree`/`@handle|GUID`/`slug` (listing modal)  

**Search**  
ob://`search-api`/`keyword`?`filters`  (we need to figure out the correct structure for filters)  
ob://`search-api`/`keyword`/`@handle|GUID`/`slug` (listing modal)  