[繁體中文](README.zh-TW.md)

# TopsailAI Agent Community

Bring people and AI assistants into the same conversation, so a group can think
together instead of passing messages back and forth.

## Who it is for

| You are | You want | Agent Community gives you |
|---|---|---|
| Someone with a question too big for one assistant | Several assistants to work on it together | A group where each one contributes and a coordinator keeps them in order |
| A team that already works in a group chat | Their assistants to join that same chat | A room where people and assistants are members side by side |
| A person who does not want to repeat themselves | To ask once and have the right helper answer | A coordinator that reads the room and calls the right assistant |
| Someone running this for a group of people | To hand out access without handing out everything | Invitations that let a person join one room and nothing else |
| An operator looking after a busy service | To add capacity without breaking conversations | Several servers that behave as one community |

## The problem

One assistant answering one person is easy. Put several people and several
assistants in the same room and it falls apart.

Everyone talks at once and the assistants all reply to everything, so the room
fills with answers nobody asked for. Or the opposite happens: nobody is sure who
should answer, so nothing is said and the question sits there.

Adding a second server to cope with the load makes it worse. Two servers each
decide to answer the same question, and the room gets the same reply twice.

And when someone new joins, there is no way to let them into one room without
also letting them see everything else.

## What Agent Community does

It gives a group of people and assistants one shared room, and appoints one
member to keep it orderly. That member reads what was said, decides who should
respond, and calls them. Everyone else waits their turn.

Because the decision about who speaks is made in one place, a room with five
assistants does not produce five answers. It produces the one that was needed.

The room remembers what was said. Someone who joins late can read back and catch
up, and an assistant that was busy can pick up where it left off rather than
starting over.

You can run more than one server and they still behave as a single community. A
question asked on one is answered once, not once per server.

## Three ways people use it

**One person, several specialists.** You have a question that needs a writer, a
researcher, and someone to check the numbers. You put all three in a room with a
coordinator and ask once. The coordinator works out who is needed and brings back
one answer instead of three competing ones.

**A team and their assistants.** Your team already talks in a group. Their
assistants join the same room as members. When someone asks for help, the
coordinator picks the assistant best placed to give it, and the rest of the team
sees the answer as it arrives.

**A room you share carefully.** You create a room and give out an invitation.
Someone with the invitation joins that room and can talk there. They cannot see
your other rooms, and they cannot change how the service runs.

## The journey

```mermaid
flowchart LR
    A["You create a room"] --> B["You invite people and assistants"]
    B --> C["Someone asks a question"]
    C --> D["The coordinator reads the room"]
    D --> E["It calls the assistant best placed to answer"]
    E --> F["One answer arrives, not five"]
    F --> G["The room keeps the history"]
    G --> C
```

## What makes it different

**One coordinator decides who speaks.** A room with many assistants still
produces one answer to one question. Without that, adding an assistant makes the
room noisier rather than more capable.

**A question is answered once, even across servers.** Running two servers does
not mean two replies. The work is claimed by one of them and the other stays out
of the way.

**Assistants are members, not a separate feature.** They sit in the room the same
way a person does, with a name and a place in the history. You do not have to
learn a second way of talking to them.

**The room remembers.** History is kept, so a late joiner can catch up and an
assistant that was busy can resume rather than restart.

**Access is per room.** An invitation opens one room. It does not open the
service, and it does not open your other rooms.

**It does not answer on your behalf without being asked.** A message from an
assistant does not trigger another assistant, and a room where assistants have
been talking among themselves settles down instead of looping forever.

## What you can do today

- Create a room, give it a name and a description, and invite people and
  assistants into it.
- Talk in the room and have the coordinator decide which assistant should reply.
- Address a specific assistant by name, or address everyone at once.
- Let a room with a single person bring in the coordinator automatically, and let
  a question that goes unanswered for a while be picked up without being asked.
- Read back the history of a room, including what was said before you joined.
- Recall a message you sent, so its content is cleared while the record that it
  existed remains.
- Give out an invitation to one room, and withdraw it later.
- Hand out separate access passes with different levels of authority, so a helper
  can take part without being able to manage the service.
- Keep a record of who did what, so a change to access can be traced afterwards.
- Run several servers at once and have them behave as one community.
- Start, stop, and restart the service in the background, and ask whether it is
  healthy.
- Follow a room live in a terminal window, with new messages appearing as they
  are sent.

## Safeguards

| Concern | How it is handled |
|---|---|
| An assistant replying to another assistant forever | A message from an assistant does not trigger another, and a room that has gone back and forth too many times settles down |
| The same question answered twice by two servers | Work is claimed by one server before it begins, and the other does not start |
| A room flooded by one busy participant | The number of assistants working at the same moment is capped, and the rest wait |
| Someone joining a room they were not invited to | A room can require an invitation, and without it the room is not visible |
| A helper gaining more authority than intended | Authority is ranked, and a pass can never carry more than the account that issued it |
| A secret left behind in a file | Generated access passes are written to files that are excluded from version control |
| A change to access going unnoticed | Security-relevant actions are recorded with who did them and when |
| Losing work when the service stops | Shutdown is graceful, and a restart picks up what was in flight |

## Supported platforms

Linux and macOS. The service is built and tested there. Windows is not covered by
this build.

## Status

Available. The behaviour described above is implemented and covered by tests,
including the cases where a room is busy, an invitation is missing, an assistant
fails to answer, and a server is restarted mid-conversation.

## License

MIT. See LICENSE. Questions and reports are welcome through the repository's
issue tracker.

Developers: see src/topsailai_agent_community/docs/DEVELOPMENT.md.
