# Webex SR Sync Bot

A Python bot that watches Webex rooms for new service request (SR) messages,
decides who should handle each one, and posts a tagged copy to a team room.
Built to remove a repetitive manual triage step from a support workflow.

## What it does
- Watches one or more source rooms for new messages
- Finds the SR number in each message 
- Reads the on-duty rotation list from the target room
- Tags the next two engineers in the rotation, or the original owner if the
  SR was already assigned (marked as a "RECALL")
- Skips forwarded messages, cards and completed items

## How it works
1. Loads the rotation list and existing SR assignments from the target room
2. Polls the source rooms every few seconds for new messages
3. Filters out messages that should not be forwarded
4. Looks up each person's Webex ID and posts a message with @mentions
5. Remembers processed message IDs so nothing is posted twice during a run


## Tech
Python, Webex REST API, requests

