## Yngwie.Node ([YngwieNode](#yngwieNode))
### [CONSTRUCTOR](#node)
### Instance Methods
- [append](#append)
- [detach](#detach)
- [children](#children)
- [appends](#appends)
- [insertBefore](#insertBefore)
- [replaceWith](#replaceWith)
- [clone](#clone)
- [parse](#parse)
### Static Methods
- [init](#node_init)
- [parse](#node_parse)

## Yngwie.Element ([YngwieElement](#yngwieElement))
### [CONSTRUCTOR](#elem)
### Instance Methods
- [tagname](#tagname)
- [attribs](#attribs)
- [hasAttribute](#hasAttribute)
- [getAttribute](#getAttribute)
- [setAttribute](#setAttribute)
- [removeAttribute](#removeAttribute)
- [text](#text)
- [removeText](#removeText)
- [getElementsBy](#getElementsBy)
- [getElementsByTagName](#getElementsByTagName)
- [getElementsByAttribute](#getElementsByAttribute)
- [getElementsByClass](#getElementsByClass)
- [getElementByID](#getElementByID)
- [on](#on)
- [clone](#elem_clone)
- [render](#render)
### Static Methods
- [init](#elem_init)
- [renderTo](#renderTo)
- [inject](#inject)

## Yngwie.TextNode ([YngwieTextNode](#yngwieTextNode))
### [CONSTRUCTOR](#textNode)
### Instance Method
- [text](#textNode_text)
- [append](#textNode_append)
- [render](#textNode_render)
- [clone](#textNode_clone)
### Static Method
- [init](#textNode_init)

## Yngwie.Listener ([YngwieListener](#yngwieListener))
### [CONSTRUCTOR](#listener)
### Instance Methods
- [add](#listener_add)
- [clone](#listener_clone)
- [render](#listener_render)
### Static Methods
- [init](#listener_init)

## Yngwie.Transform ([YngwieTransfrom](#yngwieTransform))
### [CONSTRUCTOR](#transform)
### Instance Methods
- [toNODE](#transform_toNode)
- [toSTRING](#transform_toString)
- [toYngwie](#transofmr_toYngwie)
### Static Methods
- [init](#transform_init)
- [toNODE](#tranform_toNode_static)
- [toSTRING](#tranform_toString_static)
- [toYNGWIE](#tranform_toYngwie_static)
- [getType](#transform_getType)

## Yngwie.Error ([YngwieError](#yngwieError))
### [CONSTRUCTOR](#error)
### Instance Methods
- [log](#error_log)