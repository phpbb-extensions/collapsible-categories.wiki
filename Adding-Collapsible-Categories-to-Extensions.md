## NOTE: THIS IS A DRAFT. CONTENT IS SUBJECT TO CHANGE

Adding Collapsible Forum Categories to an existing extension is easy for an extension author to achieve.

Collapsible Categories (CC) is based around the structure of phpBB Prosilver's forum category layout. That's the element with the `forabg` class and the content to be hidden inside the element with the `topiclist forums` classes. If your extension already uses these classes and elements, it should be very easy to integrate. If not, you may need to re-work your extension or more deeply integrate new code into your extension based off of CC's template, javascript and CSS files.

This guide will use the Welcome on Index (WOI) extension by Stoker as an example.

It should be just as easy to modify any other applicable extension, such as MChat or Shoutbox, by referencing this guide. The main modifications are:
* [Add our template code to your template](#the-template-code)
* [Add our php code to populate the new template variables](#the-event-listener)
* [Update the services.yml with the new dependency variables](#the-services.yml)

## The Template Code

CC's template events are designed for the `forumrow` loop and can not be used by WOI. WOI displays a single (non-looped) `forabg` element on the index page, so we need to hard code some template code into the WOI `index_body_mark_forums_before.html` file, loosely based on what is in CC's template events.

Add the following anchor point just before `<div class="forabg">` so you have:
```html
<a class="category<!-- IF S_FOO_HIDDEN --> hidden-category<!-- ENDIF -->" 
    style="display: none; height: 0"></a>
	<div class="forabg">
```
> Note that it has a custom variable `S_FOO_HIDDEN`. It can be renamed to whatever makes sense for your extension.

Next add the button code after the first closing `<dl>` tag, so you have something like:
```html
<dl class="icon">
	<dt><div class="list-inner" style="width:90%;">{L_WELCOME_TO_MOD} {SITENAME}</div></dt>
</dl>
<a href="{U_FOO_COLLAPSE_URL}" 
    class="collapse-btn collapse-<!-- IF S_FOO_HIDDEN -->show<!-- ELSE -->hide<!-- ENDIF -->" 
    data-hidden="{S_FOO_HIDDEN}" 
    data-ajax="phpbb_collapse" 
    data-overlay="true" 
    title="{L_COLLAPSIBLE_CATEGORIES_TITLE}" 
    style="display: none; line-height: 0;"></a>
```
> Note the custom variables `U_FOO_COLLAPSE_URL` and `S_FOO_HIDDEN`.

If the element being collapsed does not have both the classes `topiclist forums` then you must add the class `collapsible` to the element that is being collapsed/expanded. For example, the MCHAT extension would be changed to:
```html
<div class="postbody mChatBodyFix collapsible">
```

## The Event Listener
Now we need to assign the two template variables `U_FOO_COLLAPSE_URL` and `S_FOO_HIDDEN` using code based off of CC's own event listener.

In WOI's `event.php` class, add the following code to the `main()` function:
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
The `main()` function is the event used to load WOI on the index page, so it is the logical location to define our two template events. Note that our code uses the `$template`, `$helper` and CC `$operator` objects, so those need to be added to the class constructor as dependencies.

In order to allow WOI to function in case CC is not installed, we need to make sure CC is an optional dependency. This is done by making the `$operator` from CC default to `null` in the constructor, and is also the reason the above code is wrapped in the conditional `if ($this->operator !== null)`.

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
> These changes are just suggestions. Your extension may require different names for the objects and can place this code wherever works best for your extension's design.

## The services.yml
Finally, the `services.yml` needs to be updated with the additional dependencies we added to the event class constructor. Special note should be paid to the CC operator class, which is made optional by adding a `?` to it:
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
With just those few minor modifications, CC will be integrated into WOI