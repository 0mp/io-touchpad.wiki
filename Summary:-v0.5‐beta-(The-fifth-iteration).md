# Issues from within the scope of the fourth iteration

## Documentation

### Architecture (@[RjiukYagami])

Issues: [#112](../issues/112)

* Added the architecture views of are based on the "4 + 1 architecture" idea.
 * _Logical View_
 * _Process View_
 * _Development View (subsystem decomposition)_

Link to [the architecture document](https://github.com/0mp/io-touchpad/wiki/Documentation:-Architecture).

### Update the vision document (@[0mp])
Issues: [#181](../issues/181)

- Updated the milestone and the vision document. 
- Created this Wiki page.

### Improve non-functional requirements  (@[0mp])
Issues: [#178](../issues/178)

- Changed the name of the _modifiability_ section to _extensibility_.
- Split _Non-functional requirements_ to _Programming guidelines_ and _Non-functional requirements_.

### Fix use cases (@[0mp])
Issues: [#179](../issues/179)

- Redesigned [the use cases Wiki page](https://github.com/0mp/io-touchpad/wiki/Documentation:-Use-cases).
- Created [a new diagram](https://github.com/0mp/io-touchpad/wiki/Documentation:-Use-cases#diagram).
- Added [the use cases for all the subcommands](https://github.com/0mp/io-touchpad/wiki/Documentation:-Use-cases#use-cases).
- Applied the suggestions from the [#179](../issues/179) issue.


## Features (@[michal7352])
Issues: [#126](../issues/126)

Now, the user can export the current state of his/her settings (stored in files of classifier and databox) and import them anytime.

**THIS FEATURE WASN'T MERGED ON TIME**


## Performance 
Issues: [#166](../issues/166), [#42](../issues/42)

### Improve performance by eliminating the actively waiting while loops ([#42](../issues/42)) (@[0mp])

The changes in the source code are available [here](https://github.com/0mp/io-touchpad/pull/182/files).

- Removed the while loops which were actively waiting. 
- Introduced a `condiditon` variable which is shared between threads. It allows:
 - the application thread to go to sleep if:
    - there are no new points to process;
    - the set of points collected so far is not ready to be treated as one symbol;
 - the listener thread 
    - to wake up the application thread if it added a new point onto the queue.
- The performance increased significantly; before this improvement the app took 100% of the CPU time and now it dropped down to 2%.

## Tests (@[piotrekp1])
Issues: [#143](../issues/143) 

Split classifier functions into smaller functions, created tests for classifier

## Refactoring (@[piotrekp1])
Issues: [#138](../issues/138), [#166](../issues/166), [#143](../issues/143)

### [#138](../issues/138) (@[piotrekp1])

Changed the way we open files in classifier from 'open do close' to 'with open'.

### ([#143](../issues/143)) (@[piotrekp1])

Didn't refactor classifier, couldn't find a convenient way (or at least good enough
to not be refactored week after) to refactor it.

### ([#166](../issues/166)) (@[piotrekp1]) 

Didn't do it because we planned to first refactor Classifier, and I didn't manage
to refactor it.

## UX
Issues: [#165](../issues/165), [#177](../issues/177)

### ([#165](../issues/165)) (@[michal7352])

- Added suitable messages.

**THIS FEATURE WASN'T MERGED ON TIME**

### Improve the help message of the `redraw` subcommand ([#177](../issues/177)) (@[0mp])

- I updated the description of the subcommand in the help message.

# Extras

[0mp]: https://github.com/0mp
[RjiukYagami]: https://github.com/RjiukYagami
[michal7352]: https://github.com/michal7352
[piotrekp1]: https://github.com/piotrekp1