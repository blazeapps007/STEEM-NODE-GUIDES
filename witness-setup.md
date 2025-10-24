# How to Set Up a Steem Witness Node

This guide explains how to set up a Steem witness node using either a blockchain snapshot or by syncing directly from the network. Both methods work with the same Docker setup.

---

## 1. (Preferred) Start with a Snapshot

Snapshots greatly reduce sync time. To use one:

1. Download the latest snapshot from:

   ```
   https://files.steem.fans/
   ```

   Look for a file named:

   ```
   steem_witness_<DATE>.lz4
   ```

2. Decompress and extract:

   ```bash
   lz4 steem_witness_<DATE>.lz4
   tar -xzvf steem_witness_<DATE>.tar
   ```

   You will now have a `blockchain` folder.

3. Move the folder into your witness directory. Example:

   ```bash
   mv blockchain /home/WITNESS/blockchain
   ```

---

## 2. (Alternative) Sync Without a Snapshot

If no snapshot is available, you can still start from scratch:

1. Go to your witness directory:

   ```bash
   cd /home/WITNESS
   ```

2. Launch the node with Docker Compose (see below).
   The node will begin syncing blocks directly from the Steem network.
   This may take a long time compared to using a snapshot.

---

## 3. Create the Docker Compose File

Inside `/home/WITNESS`, create `docker-compose.yml`:

```yaml
version: '3'
services:
  witness:
    image: ety001/steem-mira:0.23.1
    container_name: WITNESS
    ports:
      - "2001:2001"
    volumes:
      - /home/WITNESS/witness_node_data_dir:/steem
    command: steemd --data-dir=/steem
```

---

## 4. Start the Witness Node

Run:

```bash
docker-compose up -d
```

* If you placed a snapshot in `/home/WITNESS/blockchain`, the node will use it.
* If not, it will begin a full sync from the network.

---

## 5. Networking Notes

* The `docker-compose.yml` already includes defaults for a peer-to-peer (p2p) node.
* By default, your node will listen on **port 2001** of the host server.
* If a domain name points to your server, others can use it as a p2p endpoint in the form:

  ```
  yourdomain.com:2001
  ```

---

## 6. Sync and Configuration

1. Wait until the node is fully synced with the network.

2. Stop the container:

   ```bash
   docker-compose down
   ```

3. Edit the config file inside `witness_node_data_dir/config.ini`. Add:

   ```
   witness = "yourwitnessname"
   private-key = "yourprivatekey"
   ```

   Replace with your actual witness account and signing key.

4. Restart:

   ```bash
   docker-compose up -d
   ```

---

## 7. Monitor the Node

* View logs:

  ```bash
  docker logs -f WITNESS
  ```

* Confirm block production only after your account has received votes and is scheduled as an active witness.

---

## Notes

* Snapshots are optional but save considerable time.
* The node’s p2p service is automatically active at port **2001**.
* Always secure and back up your signing key.
* Keep the server running reliably to avoid missed blocks.
