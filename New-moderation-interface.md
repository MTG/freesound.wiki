Moderation
----------

moderator goes to the moderation and gets assigned all the samples from one user in the queue. This is probably the best way to give a moderator all the same sounds in a pack. The sounds are now locked for (total-sound-length  + num_sounds * 20 seconds) after which they are released again into the queue. The moderator should be shown the time he has for moderation (count down-style).

* in moderation the user sees the sound and some extra information:
    * statistics for this user (number of sounds on freesound, time on freesound, number/percentage of "bad description" moderated sounds, number of "illegal" files)
    * statistics for this bunch of files (samplerate, bitrate, sound type for the set)
    * the messages the (previous) moderators have left about this user (see below)
    * the messages the (previous) moderators have left for this file
    * the messages the (previous) moderators have sent to this user about this file
    * how many file still to go in this batch

* the moderation:
    * options:
        * OK + whitelist this user -> action = pass file to site and whitelist user
        * OK -> action = pass file to site
        * DEFER sample
            * defer because of bad description (user has to fix this) -> action = put file in "deferred" queue and send automatic msg to user
            * defer because you want to ask the user a question (legality question?) -> action = put file in "deferred" queue and send "manual" msg to user (include text field here!)
            * wrong description language (i.e. a language the moderator does not understand) -> action = put file in "deferred" queue and send automatic msg to user
            * broken sound -> action = put file in "deferred" queue and send automatic msg to user. For example: a sound with 50s silence.
        * NOT OK
            * possible illegal sound -> action = delete sound and increment the counter of illegal files, notify user
            * song instead of sound -> action = delete sound (users hardly ever try again), notify user
            * a language none of the moderators understand, notify user
        * just delete
            * sound just gets deleted (this option is useful if user has contacted moderators or told moderators something about sound)
    * a field to add "moderator only" comments about this file
    * a field to add "moderator only" comments about this user ("like madonna too much - be careful of his samples")
    * all communication between users and moderators is stored
    * the final moderator is stored for each file, so we know who moderated the file
    * what should we o about files that are deleted and the users come back and complain ("you deleted my file for a bad reason")?
    * "apply moderation to all samples in this pack" <- might be difficult

* deferred sounds:
    * are deleted after they have been in the deferred queue for 60 days
    * create a support ticket in the support qeue:
        * for moderators: URL to moderation page for this sound
        * for user: URL to sound so he/she can edit/view
    * resolution of deferred is manual, but when should the moderators be signaled this file is ready to look at again??
        * perhaps a link the user needs to visit?
        * perhaps reply to support ticket email?

* there needs to be some kind of notification message for the moderators: "hello moderator, the amount of pending files has risen above XYZ, HELP!". Perhaps via twitter?


Technical implementation ideas/brainstorms/..
----------

* have a url per sound that always points to the moderation interface for a particular sound but only accesible for admins. This is also useful AFTER the moderation of a sound:
e.g. http://www.freesound.org/people/acclivity/sounds/5/moderation/