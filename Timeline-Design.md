# Timeline Design

Timeline is one of the main concepts in the UI of NGS. Take bash history and generalize it ... a lot.

TODO: sketch.

## Definition

Timeline is a group of events, ordered on a time axis. The events are of different types.

Sample event types:

* External program run:
	* Start
	* Output (maybe batched? needs design or will create dumpster like in other shells)
	* Progress
	* Log message
	* Finish
* Note (user added a note) / Chat message (is there a difference)?
* Monitoring notice such as service X is up/down.
* A metric at the given point in time.
* Annotation - a comment by a user about particular event, with the reference to an event
* Scheduled event such as downtime start/end
* Planned command to run (maybe, related: playbook)
* Assignment of a user (who supposed to run planned command)
* Synthetic - NGS detected situation X (.env file and started using it) (is it different from NGS log entry?)


TODO: phrase this: section, probably note, with starting and ending checks. Example: Note "Set DNS TTL to 5 minutes" + check "dig ....".

## Requirements

### Sharing

It should be possible to share Timeline, nearly real-time. Use case: 2 or more people fixing a production issue. Each participant should be able to see merged Timelines from all involved people in one place. Appended events should appear immediately in that view. The view should probably be the same as the interactive view of the person. That would allow seeing what others are doing while typing your own commands. TODO: sketch.

It should be of course clear in that mixed view what's the source of any given event/widget.

There should be a way to clearly define and distinguish the acting user in the UI.

### Tagging

Ability to tag any object. (maybe; need to see use cases)

### Integrations

Timeline should support multiple sources of information. Whenever possible, link to original should be available.

Links to help should be provided. Examples:

* `aws ec2` could be linked to the online help of the AWS CLI.
* CloudFormation documentation link from appropriate widget.

### Playbooks

It should be easy to "instanciate" a set of commands and "play" them one by one, stopping between the commands to check that everything is OK. Maybe just run the commands sequentially until failure and provide a way to resume from that point, after manually fixing the problem. TODO: sketch.

## Design

Each Timeline will have it's own unique ID. This will assist sharing, etc.
