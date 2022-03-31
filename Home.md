
# main
```mermaid
sequenceDiagram
CLI ->> main: main(input, output)
main ->> Manager: «create»
loop for inputs
main ->> main: read a line
main ->> Manager: processCommand(line)
Manager -->> main: result
main ->> main: write result to output
end
main ->> Manager: «destroy»
```

#