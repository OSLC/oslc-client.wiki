Use rdflib.

rdflib does not handle parseType=‘XMLLiteral’ properly. It currently sets the property to the DOM for the whole property (not just its content). It should set the property to the  XML text in the property content, parsed and normalized (attributes sorted).
