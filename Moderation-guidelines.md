## Moderation

This is intended as documentation for freesound administrators who want to moderate newly described files.

Once you have been added to the freesound admin group, new links will appear on various pages for you while logged in. While on the main page, you will see a link to the "admin pages" section above your username, along with a count of how many samples are awaiting moderation (if any).

Clicking this will take you to the administration area, which will prompt you for a password. You should have been given this password already; if not, please ask Bram. Once you have logged in, you should remain authenticated for the duration of your browsing session.

From this panel, you may pull up several information pages, or go straight to the moderation queue by clicking "Moderate files".

## The moderation panel

"Moderate files" will take you to the moderation panel. This will present you with several moderation options, along with an overview of the uploaders with waiting files and a information about the sample currently being moderated along with a preview.

You can select several moderation options for each sample:

* OK

 * This will approve the sample, and send an approval email to the uploader.

* OK, bad description

 * This will approve the sample with a "bad description" status, and send an approval email to the uploader notifying him about the bad description.

* Not OK:

 * Incompatible sound:...

  * This will delete the sample because freesound cannot read the file format, and send an email notice to the uploader.

 * Possible illegal sample:...

  * This will delete the sample because it may be a violation of copyright, and send an email notice to the uploader.

 * Song instead of sample:...

  * This will delete the upload because it is a complete song, and send an email notice to the uploader.

 * Wrong language: your sample...

  * This will delete the sample because the description is in a language other than english, and send an email notice to the uploader.

* just delete

 * This will delete the sample, and will not send an email notice to the uploader. For instance: blatant copyright violation like someone uploads a song by madonna.

* defer

 * This will move the sample from the moderation queue to the deferred list, where it may be moderated later. It will not send an email notice.

* defer & mail bad description (using your email address)

 * This will move the sample to the deferred list and send an email to the uploader telling him that he needs to follow the enclosed link and improve his file descriptions before his samples are approved.

* OK +whitelist user

 * This approves the sample and adds the user to the whitelist, meaning that his samples will never be on the moderation queue again and instead will appear directly on the site after being described. Use with extreme discretion! It's best to consult with Bram first.

## The deferred list

To access the list of deferred files, select "Moderate deferred files" from the administration area. This pulls up a list of samples.

You can moderate each individually by selecting the sample name, or do a batch action by selecting the checkboxes next to the samples you want to moderate and selecting the "moderate checked files" button at the bottom.

Files may be deferred for any number of reasons, and deferring a file allows you to continue moderating new samples while waiting for user response or action on a few files. As mentioned above, files with bad descriptions may be deferred with the "defer & mail bad description" option. Samples which are possible copyright violations but which you don't want to reject outright may be deferred normally, but please remember to email the uploader yourself and ask them about the copyright situation of the files in question.
Please keep in mind that the moderator who deferred the files in the first place probably had a good reason, usually pending user action of some sort (better descriptions, copyright verification, etc.) Check with other administrators if you want to moderate files on the queue that were not placed there by you.

## Moderation tips

Here is some advice to help you make decisions when moderating files. Please feel free to add your own advice here.

## Spotting illegal content

Identifying content which may infringe on someone's copyrights is probably the hardest part of the job. If you can clearly recognize the sample as being taken from a popular song or movie, you should of course flag the sample as "Not OK: Possible illegal sample." However, it is not often so clear-cut, although there are certain signs you should look for.

If you suspect a sample is illegal, check the format, bitrate, and sample rate of the file. Low bitrates (usually 8 bit) or with varying bitrates (VBR) indicate that the file was downloaded from the web. Users uploading samples with widely different bitrates between individual files are also suspicious. You may want to note common web formats like mp3 and wav, though keep in mind that many legitimate uploaders make use of these formats.

It may also be helpful to do a web search for terms the uploader entered in the file description or tags.
If you have doubts about the legality of a sound, defer the sound and contact the user. Most users will tell you if they made sounds themselves or if they "found it on a website".

Sounds that come from websites that say that the sounds are "free" most of the time are NOT compatible with the creative commons licenses.

## Good description standards

Deciding what constitutes a good description is largely a matter of your own judgement, but here are a few guidelines:

* For synthesized sounds, a brief description may be sufficient, i.e. "jazzy glissando, synthesized." If the uploader states the program or language they used to create the sound, even better.

* For field recordings, a more detailed description is expected. Where it was recorded, what kind of mic/recorder setup was used, etc. make for a good description. The bare minimum would be something like "nightingales recorded in my backyard in Slough, UK." Something even less descriptive, such as "birds in the yard" may constitute a description poor enough to be marked as "OK, bad description."

## Picture

If the picture of a sound doesn't appear there are two possibilities:

* I has not been generated yet. The picture will be generated shortly (you see a message in place of the image)

* Incompatible sound. The sound is encoded in an incompatible format or codec (like mu-law) and should be discarded.

If the sound is very long the picture may appear all white. This is normal: since the sound must be loaded into memory for computing the color, long sounds are left white in order to save resources in the server.

## Some final words from Bram

If it's a good sound, always scale your opinion upwards. I very frequently just choose "ok, bad description";)