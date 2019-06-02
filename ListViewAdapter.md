# Classes
**class** | **ViewHolder**
---|---

# Public Member Functions
**type** | **function** | **details**
---|---|---
_constructor_ | **ListViewAdapter (List< TMapPOIItem > list, Context context)** | constructor of ListViewAdapter More...
_int_ | **getCount ()** | get list size
_long_ | **getItemId (int position)** | get item id
_Object_ | **getItem (int position)** | get item
_View_ | **getView (int position, View convertView, ViewGroup parent)** | floating view of item on list

# Private Attribtues
**type** | **attribute**
---|---
_Context_ | **context**
_List< TMapPOIItem >_ | **list**
_LayoutInflater_ | **inflate**
_ViewHolder_ | **viewHolder**

# Constructor & Destructor Documentation
> ## ListViewAdapter()
> ###### hi.world.hello.myapplication.ListViewAdapter.ListViewAdapter	(	List< TMapPOIItem > 	list, Context 	context )		
> * constructor of ListViewAdapter
> * __Parameters__
>   - list	list
>   - context	context of current scene

# Member Function Documentation
> ## getCount()
>> ###### int hi.world.hello.myapplication.ListViewAdapter.getCount	(		)	
> * get list size
> * __Returns__
>   - list size

> ## getItem()
>> ###### Object hi.world.hello.myapplication.ListViewAdapter.getItem	(	int 	position	)	
> * get item
> * __Parameters__
>   - position	current item's location in ListView
> * __Returns__
>   - the pointing item information

> ## getItemId()
>> ###### long hi.world.hello.myapplication.ListViewAdapter.getItemId	(	int 	position	)	
> * get item id
> * __Parameters__
>   - position	current item's location in ListView
> * __Returns__
>   - current position of the item

> ## getView()
>> ###### View hi.world.hello.myapplication.ListViewAdapter.getView	(	int 	position, View 	convertView, ViewGroup 	parent )		
> * floating view of item on list
> * __Parameters__
>   - position	item's position
>   - covertView	view
>   - parent	

# Member Data Documentation
> ### context
> ###### `private` Context hi.world.hello.myapplication.ListViewAdapter.context

> ### inflate
> ###### `private` LayoutInflater hi.world.hello.myapplication.ListViewAdapter.inflate

> ### list
> ###### `private` List<TMapPOIItem> hi.world.hello.myapplication.ListViewAdapter.list

> ### viewHolder
> ###### `private` ViewHolder hi.world.hello.myapplication.ListViewAdapter.viewHolder




