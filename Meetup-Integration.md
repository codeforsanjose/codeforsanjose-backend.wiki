### Overview

Meetup integration has a simple flow.

A small library was written to establish a connection to Meetup's version two API and pull all upcoming events. The code from this library is integrated with the background job solution to continuously poll Meetup on a configurable time limit and pull data into SQLite via Active Record.

### Secrets

Meetup integration just requires one secret: the key needed to authenticate against Meetup's API. The key needs to be stored as a shell variable and loaded by [Figaro](https://github.com/laserlemon/figaro). The key is passed into the instantiation of the `MeetupWrapper` class.

See: [[Managing Secrets|Managing-Secrets]]