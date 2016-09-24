# Overview

The RFID-based boat tracking system supports integration with [IFTTT](http://ifttt.com) using the [Maker channel](https://ifttt.com/maker). To use this feature, create an IFTTT account and connect to the maker channel. There, you'll see a key that's use to trigger events that you can then use in IFTTT recipes. Copy the key and then sign in to your BookedScheduler account. Go to your account profile page, edit the "IFTTT Channel key" attribute, copy your channel key there and save your changes.

There are two kinds of IFTTT triggers that are supported. System-level events are intended for use by the system administrator or boathouse manager. These events are sent to the maker channel associated with the BookedScheduler user account that you set up for the BoatTracker bot. Resource-level events are sent to all of the administrators of the resource. For private equipment, this would normally be the owner(s).

To use the IFTTT maker channel, you also need to know the name of each trigger that you want to connect to an action. Triggers may also include up to three data fields that you can use in your IFTTT actions. The tables below show each of the supported events, and the contents of their data fields.

# System-level events

## boat_out - sent when a boat is seen leaving the boathouse
*data1* - the timestamp for the event

*data2* - the name of the boat

*data3* - the name of the door where the boat was detected

## boat_in - sent when a boat is seen entering the boathouse
*data1* - the timestamp for the event

*data2* - the name of the boat

*data3* - the name of the door where the boat was detected

## new_tag - sent when a tag is seen that isn't associated with a boat yet
*data1* - the timestamp for the event

*data2* - the unique identifier of the RFID tag

*data3* - the name of the door where the tag was detected

This event should be used to allow new boats to be enrolled into the system. Create an IFTTT recipe that send you an email when the *new_tag* trigger is seen. Be sure to include the RFID tag identifier in the email subject or body.

Then, take a set of tags that you want to attach to one or more boats (typically two per boat) and label them 1, 2, and so on. Walk under the RFID antenna with tag 1, then tag 2, and so on, making sure to keep the other tags far away from the reader until it's their turn to go under the antenna. When you're done, you'll have a set of email messages containing the id's for all of your tags and you can copy and paste them to the BookedScheduler boat resource where you plan to mount them.
