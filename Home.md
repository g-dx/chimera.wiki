Data Relationships

* Choker 
 - IN: peers(wire & speeds)
 - OUT: new optimistic unchoke, list of peers to choke, list of peer to unchoke

* Picker
 - IN: piece map, peers(wire, speeds, "outstanding" queue sizes)
 - OUT: REQUESTs to send for each peer

* MessageHandler
 - IN: specific peer(wire, bitfield, "outstanding"
 - OUT: messages to peer, messages to disk, updates to piecemap, updates to bitfield, updates to "outstanding"
