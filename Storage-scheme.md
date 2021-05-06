This tools relies to comments before any peer. It's possible to move existing peers to managed ones.

Peer looks like that:
```ini
# priv_key: <Private key> ; comment: <Name of peer>
[Peer]
PublicKey = Be3MPik3D3T67mSO3c9bdNpB9j6d+6FItu9fOkQxPFg=
AllowedIPs = 10.150.200.2/32
```

New peers will be added on top of highest IP among all peers.