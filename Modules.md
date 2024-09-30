The idea is to migrate step by step to MVC.

So in the the first step some part will run in MVC and other parts in WebForms.

So to have a working site we need actually to have all modules supporting MVC ans WebForms.

Actually to add MVC support to a existing WebForms module module a Mvc Controller and Razor files (.cshtml).

The razor files need to be created inside a Views subfolder of the module.

Each module control need : 
1) controller with name equal to Module FolderName and action equal to Control source filename.
2) [optional] a class equal to Control source filename + 'Control' in the same name space and assemble as the business controller.
