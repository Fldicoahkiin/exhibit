# More than one board, and copies

## Several boards

A conversation can need more than one board. Serve the folder that holds them, and they open at one address. The name at the head of the board unrolls a list of them in which the person switches:

```
python3 "${CLAUDE_SKILL_DIR}/scripts/board.py" serve <folder of boards>
```

Serve it this way from the first board on. A board you build in that folder later joins the list by itself, and the person is told. A folder of pages in it that has been opened once stands there too. One `wait <folder of boards>` listens to all of them and prints what the person did under the title and the folder of each board; `read` and `show` take the folder as well. Every other command takes the folder of one board.

Make another board for:

- another subject, when it shares few of the ideas and sources of the first;
- another version of the thinking, when the person should be able to hold it against the earlier one. Copy the document, keep the ids of the ideas that stay, and say in the title what is different. Going from one to the other then stays at the same idea, what moved is seen to move, and the board says how many ideas were added, dropped or changed and goes to each. An idea with a new id counts as another idea;
- another side of a matter that needs ideas of its own, such as what it costs beside how it works.

Stay on the same board when a line of thought goes on, and use a view when the same ideas only have to stand in other places. Two or three boards are a choice the person can see; more, and they have to remember what is where.

The person can open an empty board, copy one to go on from it, rename boards, move them in the list and put them away. `read` tells you of a board they opened or copied. A copy is their next version: work there, and leave the one it came from as it is.

## A copy for someone else

`board.py export <board folder> board.html` writes the board into one file that opens without a server, pages included. It keeps no changes; the person copies theirs out as text. With a folder of boards, `board.py export <folder> <new folder>` writes a site of all of them, with the list at the head, to put on any web server. Putting it there publishes everything the boards cite, so do it only when the person asks for it.

Everything the board cites goes with it: the whole of each statement, paths and cited lines, commands and their output, the subject of each listed commit. Look at what comes along before you cite or export, since a message or an output can hold names, keys or a third person's words. End a `said` source before the private part, narrow `lines`, or ask. Published text is paraphrased and linked and never reprinted, because it is its author's to publish.
