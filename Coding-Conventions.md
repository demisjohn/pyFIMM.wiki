
## nodestring: include trailing `.`
eg.

    self.nodestring = "app.subnodes[1]."

subsequent usage then leaves out the `.`, eg.

    fimm.Exec( self.nodestring + "evlist.update" )


