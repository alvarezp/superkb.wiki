[[Category:Configuration directives]]

== Syntax ==
SUPERKEY_RELEASE_CANCELS ''value''

== Description ==
Sets if a press/depress (as opposed to press/hold) of the activator key should be interpreted as "not about us" and, thus, be replayed to the currently active application.

== Parameters ==
; ''value'' (default 1)
: 1 if the key should be automatically replayed; 0 if not.

== Examples ==
* SUPERKEY_RELEASE_CANCELS 1
* SUPERKEY_RELEASE_CANCELS 0

== Version availability ==
SUPERKEY_RELEASE_CANCELS is available since version 0.13.