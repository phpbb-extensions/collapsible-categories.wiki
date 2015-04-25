## NOTE: THIS IS A DRAFT. CONTENT IS SUBJECT TO CHANGE

Adding Collapsible Forum Categories to an existing extension should be fairly easy for an extension author to achieve.

Collapsible Categories (C.C.) is based around the structure of phpBB Prosilver's forum category layout. That's the element with the `forabg` class and the content to be hidden inside the `topiclist forums` element. If your extension already uses these classes and elements, it should be very easy to integrate. If not, you may need to re-work your extension or more deeply integrate new code into your extension based off of C.C. template, javascript and CSS files.

This guide will use the Welcome on Index (W.o.I.) extension by Stoker as an example.

There are three W.o.I. files that require modification:

#### The Template Code:
C.C. template events are designed for the `forumrow` loop and can not be used by this extension. W.o.I. displays a single `forabg` element on the index page, so we need to hard code some template code into the W.o.I. `index_body_mark_forums_before.html` file, loosely based on what is in C.C. template events.

First add the following anchor point just before `<div class="forabg">` so you have:
```php
<a class="category<!-- IF S_FOO_HIDDEN --> hidden-category<!-- ENDIF -->" 
    style="display: none; height: 0"></a>
	<div class="forabg">
```
Note that it has a custom variable `S_FOO_HIDDEN`. It can be renamed to whatever makes sense for your extension.

Next add the button code after the first closing `<dl>` tag, so you have something like:
```php
<dl class="icon">
	<dt><div class="list-inner" style="width:90%;">{L_WELCOME_TO_MOD} {SITENAME}</div></dt>
</dl>
<a href="{U_FOO_COLLAPSE_URL}" 
    class="collapse-btn collapse-<!-- IF S_FOO_HIDDEN -->show<!-- ELSE -->hide<!-- ENDIF -->" 
    data-hidden="{S_FOO_HIDDEN}" 
    data-ajax="phpbb_collapse" 
    data-overlay="true" 
    title="{L_COLLAPSIBLE_CATEGORIES_TITLE}" 
    style="display: none;"></a>
```
Note the custom variables `U_FOO_COLLAPSE_URL` and `S_FOO_HIDDEN`

#### The Event Listener:
Now we need to assign those two template variables using code based off of C.C. own event listener.

In W.o.I. event.php class, add the following code to the `main()` function:
```php
if ($this->operator !== null)
{
	$fid = 'foo_1'; // can be any unique string to identify your extension's collapsible element
	$this->template->assign_vars(array(
		'S_FOO_HIDDEN' => in_array($fid, $this->operator->get_user_categories()),
		'U_FOO_COLLAPSE_URL' => $this->helper->route('phpbb_collapsiblecategories_main_controller', array(
			'forum_id' => $fid,
			'hash' => generate_link_hash("collapsible_$fid")))
	));
}
```
The `main()` function is the event used to load W.o.I. so it is the logical localtion to define our two template events. Note that our code uses the `$template`, `$helper` and C.C. `$operator` objects, so those need to be added to the class constructor as dependencies.

In order to allow W.o.I. to function in case C.C. is not installed, we need to make sure C.C. is an optional dependecy. This is done by making the `$operator` from C.C. default to `null` in the contructor, and is also the reason the above code is wrapped in a conditional `if ($this->operator !== null)`.

The constructor should look like:
```php
public function __construct(
	\stoker\welcomeonindex\core\functions_welcomeonindex $functions,
	\phpbb\template\template $template,
	\phpbb\controller\helper $helper,
	\phpbb\collapsiblecategories\operator\operator $operator = null
)
{
	$this->welcomeonindex_functions = $functions;
	$this->template = $template;
	$this->helper = $helper;
	$this->operator = $operator;
}
```

#### The services.yml
Finally, the services.yml needs to be updated with the additional dependecies we added to the event class constructor. Special note should be paid to the C.C. Operator class, which is made optional by adding a `?` to it:
```php
stoker.welcomeonindex.listener:
    class: stoker\welcomeonindex\event\listener
    arguments:
        - @stoker.welcomeonindex.functions
        - @template
        - @controller.helper
        - @?phpbb.collapsiblecategories.operator
    tags:
        - { name: event.listener }
```
With just those few minor modifications, C.C. will be integrated into W.o.I.