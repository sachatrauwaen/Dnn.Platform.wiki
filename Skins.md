The idea is to migrate step by step to MVC.

So in the the first step some part will run in MVC and other parts in WebForms.

So to have a working site we need actually to have a MVC ans a WebForms Skin.

Actually a MVC skin is created inside a existing WebForms skin.

It consist of creating razor (.cshtml) files inside a Views subfolder of the skin.

Each existing WebForms skin file (.ascx) need to be converted to a razor file in the Views subfolder.

[Example skins](https://github.com/sachatrauwaen/Dnn.Platform/tree/MVC-PAGE/DNN%20Platform/Skins/Xcillion/Skin/Views)

And the same for the containers.

[Example containers](https://github.com/sachatrauwaen/Dnn.Platform/tree/MVC-PAGE/DNN%20Platform/Skins/Xcillion/Container/Views)