# AbstractTransitionController
The AbstractTransitionController is the base for all your transitions, It contains the timelines for transitioning in and out

## Methods
Extending this class wil add a lot of functionality to your transitionController, you can see all of it in the [generated documentation](http://rawgit.com/larsvanbraam/vue-transition-component/master/docs/). See below for the most common ones!

### getSubTimeline
- Description: This method retrieves a sub timeline from a child component. This is used for when you want to nest a timeline within another timeline. 
- Parameters
	- `componentId`
		- type: `string|HTMLElement|AbstractTransitionComponent` 
		- required: *true*
		- description: *This is either the componentId, the element used in the transition component or the component instance it self.*
	- `direction`
		- type: `string` 
		- required: *false*
		- description: *Components can have multiple timelines for in/out animations here you can specify what timeline you would like to get* 
- Returns
	- `Animation`
	
### getSubTimelineDuration
- Description: This method retrieves the duration of a sub timeline.
- Parameters
	- `componentId`
		- type: `string` 
		- required: *true*
		- description: *This is the id of the component that you used while registring it.*
	- `direction`
		- type: `string` 
		- required: *false*
		- description: *Components can have multiple timelines for in/out animations here you can specify what timeline you would like to get* 
- Returns
	- `number`	

# FlowManager
The FlowManager allows you to control the flow between two pages. See the example about [page transitions](#page-transitions) for more information about this!

**For more detailed documentation please check the [generated documentation](http://rawgit.com/larsvanbraam/vue-transition-component/master/docs/)!**