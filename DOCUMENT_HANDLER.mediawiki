== Syntax ==
DOCUMENT_HANDLER ''command''

== Description ==
Specifies the program to use to launch a document bound to a key via the [[KEY DOCUMENT]] directive.

== Parameters ==
; ''command'' (default xdg-open)
: Command to execute as a prefix to the ''document'' argument of the [[KEY DOCUMENT]] directive.

== Examples ==
* DOCUMENT_HANDLER gnome-open