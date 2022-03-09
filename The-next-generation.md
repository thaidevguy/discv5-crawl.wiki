## Problems with the current generation

For simplicity of the design and implementation, in the current gen, when the
crawler finds an alive node, it will remember the node ID and never send the
node with the same node ID again.

This can't handle many scenarios.
1. When the alive node adds the attributes in the next ENR, we will not know it.
2. When the alive node removes the attributes in the next ENR, we will not know it.
3. When the alive node becomes unalive, we will also not know it.

So the assumption in the current gen is that.
1. When the crawler finds an alive node, we assume that it will always be alive.
2. When the crawler finds an alive node, we assume that it will not change its attributes.

## System design

### Prerequisite

Assuming that we have a crawler which crawls the DHT and checks if the found node is
alive or not but not check if it has seen the node ID before or not. If the check
passes, it will send the node to the caller.

### Data structure

- linked list of enode.Node ordered by most-recently-seen nodes
- hash table mapping the node IDs to items in the linked list

### Processes

When there is an alive node from the crawler, we check for attributes first
- If it doesn't have the attributes we are looking for, discard it
- If it does, then we check if the node ID is already in the hash table or not.
    - If it's not, add the node to the front of the linked list and put the mapping to the hash table.
    - If it's, move enode.Node in the linked list to the front.

At the same time, we run another worker to look at the end of the linked list
which is where the least-recently-seen nodes are.  We remove it from the
linked list and check if it's still alive and still have the attributes.
- If it's, move it to the front of the linked list
- If it's not, remove it from the linked list and also remove the mapping in the hash table.

## Rationales

As you can see in the design that adds the node from the cralwer into the data
structures, it's trivial that it does a good job on checking for the attributes
and checking for the node duplication.

The important improvement from the last gen is that we also run a worker to
check the least-recently-seen nodes to make sure that the nodes in the data
structures are still alive and have the attributes we are looking for.
