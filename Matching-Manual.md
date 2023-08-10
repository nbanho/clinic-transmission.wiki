# Pre-filtering

IDs with a duration of 10sec or less and a distance from start to end of 2m or less were considered noise and filtered from the data.

# Pre-matching

Plausible matches were linked algorithmically before the manual matching. These include:
* **Movements**: IDs with a time difference of max 10sec, a distance of max 3m, and a height difference of max 20cm.
* **Sitting**: IDs in the seating area with a time difference of max 30sec, a distance of max 0.5m, and a height difference of max 80cm (larger height difference in case the person is standing up or sitting down).

==> Accordingly, in the manual matching you have more lengthy time differences and distances to consider.

# Preliminary notes

* The marked areas of the building are not exact. For example, you may have people sitting down slightly next to it. 
* Due to the filtering of short IDs, IDs may end before the exit. If the ID moved straight towards the exit but ends 1-2m before it, it probably still exited.
* There will still be easy matches. The algorithm did not link IDs when there was more than one possible link. Manually it is easier to figure out which link is the correct one because you can visually consider the full track, in particular the moving direction.
* Possible links often have a close ID to link to, i.e. ID 64 is more plausibly linked to ID 65 than 54 is to 65. 

# Rules for manual matching

Check for possible IDs in the following order: (1) Short move, (2) Long move, (3) Short sit, (4) Long sit. Then check the following:
* If there is a plausible link without plausible alternatives, link both IDs.
* If there is a plausible link but with possibly better alternatives, then investigate the alternatives and make link that is most plausible. Note that sometimes alternatives cease because they can be matched even better to another ID.
* If there is no plausible link after (1) to (4), then either increase the waiting time even further or label the track as lost (see below). Note that especially in remote areas of the waiting room and if there are no good alternatives, you could consider even longer waiting times of more than 15min in rare cases of a person sitting. Also note that if IDs remain available for linking but are removed from the selection of IDs that you want to match further.  
* If the ID is at or close to an exit, then you can label this ID accordingly (see below), unless there is a very close ID (in time, distance and height) at the exit that you could still link it to (suggesting that the ID in fact hasn't exited yet).
* If the ID walks straight towards a treatment room, reception room or the seating area next to the TB room, there are two possibilities: a) If the ID originates from the entrance it can be both a patient or a healthcare worker (HCW). In these cases, check (1-3) short/long move and short sit. If the ID spend also considerable time in the waiting room, then it is more likely a patient and you may wait even further, i.e. also considering (4) Long sit. b) If the ID does not originate from the entrance (usually from the top-middle exit, reception room, or treatment room), then it is more likely a HCW. ==> If you think it is likely a HCW, then label it as such (see below), otherwise consider further linking or labeling as "lost" (see below). 
* If you are unsure about the link or label, you can also move on to another ID and examine this ID later again. Note that the ID will remain in the selection.

# Labels / Track ends

1. **Entered + Exited**: A clean track of an ID that starts at or close to the entrance and ends at or close to an exit, which has no further close ID that it could be linked to.
2. **Possible HCW**: An ID originating from the entrance or exits and directly going into the reception room, a treatment room, or the end of the clinic (likely further into the clinic), which has no further close ID that it could be linked to.
3. **Noise**: A short track (<1min) of an ID ID lost in the middle without entrance start or exit end that cannot easily be linked further.
4. **Lost enter**: A long track (>1min) of an ID with an unclear entrance start but a clear exit end.
5. **Lost exit**: A long track (>1min) of an ID with an clear entrance start but an unclear exit end.
6. **Lost both**: A long track (>1min) of an ID with both an unclear entrance start and an unclear exit end.

_==> Labels 1 to 3 are removed from the list of possible links for subsequent IDs and from the selection of IDs. Labels 4 to 6 remain in the list of possible links but are also removed from the selection of IDs._

# Additional remarks

* **TB room**: In the TB room, there may sometimes be only 1 person, then matching is easy and you can link IDs without looking too much into time, distance, and height difference. If there are possibly two people (the doctor and the patient), then you may use the height differences as a way to distinguish the two. 
* **Good tracks**: A good track starts at the entrance and ends at the exit. It spends multiple minutes in the clinic and, importantly, spend some time at the reception. 
* **Negative time difference**: It seems that negative time differences, i.e. the following linked ID starting 1-2secs before the previous one ended, are possible (probably due to an error in the sensor). However, although the possible links are ordered by time, if there is a possible link with a small positive time difference, then this link is probably more plausible. That is, negative time differences are only likely if the link is really close (usually <1m away) and has a similar moving direction. 
