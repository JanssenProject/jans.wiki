The are few challenges related to revocation list implementation in multi server environment.
This design is address to resolve cluster concurrent data updates in DB. Also it provides method to self recovery on node failure.

# Active node identifier

As startup node should find stalled entries in `jansNode` (`lastUdpate` happened more than 1 minute ago) table and try to attempt it lock with `lockKey` attribute. If after entry `lockKey` remain the same it means that server successfully locked this entry. If there is no stalled entries in this table it should add new entry to DB.

In this part we never remove records from DB `jansNode`. Also for any hanged JansAuth node we assign it successor to resume it work.

![Token status list 1](https://github.com/JanssenProject/jans/assets/6104200/78277009-72e5-4418-93d9-05c70e4857e7)


# Token revocation list

Another challenge is to maintain cluster token list. Implementation should provide way to update this list without data loss and concurrent data locks. Also each token mapping from token list should correctly identify token entry in DB. Proposed solution is based on block preallocation. This means that cluster node update only specific entry in DB on token status change. As result each node data update can be done at any time without delays.

![Token status list 2](https://github.com/JanssenProject/jans/assets/6104200/4a349f74-3eff-4360-bfbd-0a9376b8329f)


In this solution even after server breakdown new node instance should continue already allocated block maintain.

Also server not remove entries from DB. If block is not in use any server can reuse it again. If there is no free block node can add new entry to DB to allocate new block.

# Global token revocation list
This model allow to combine smaller pieces of token revocation list on global list generation. Server should join blocks based on jansId order. After that it can send it to cache with extirpation 30 seconds or store in another table in DB to allow reuse by other parts.

![Token status list 3](https://github.com/JanssenProject/jans/assets/6104200/23c3382e-a9d3-4e3e-a6f5-277ec8e2ba60)



