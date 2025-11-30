---------------
Mettre toute les config ip sur les machines

## ⚙️ Étapes de configuration dans Packet Tracer
1. **Configurer les adresses IPs fixes** :
   - `192.168.0.2` : Server DHCP
   - `192.168.0.3` : Server DNS et www
   - `192.168.0.4` : PC1
2. **Activer le service DHCP server ** :
   - Onglet *Services → DHCP*
   - Cliquer sur **On** pour activer
3. **Définir un pool DHCP** :
   - **Default Gateway** : `192.168.10.1`
   - **DNS Server** : `192.168.0.3`
   - **Start IP Address** : `192.168.10.2`
   - **Maximum Number of Users** : par ex. `100`
4. **Configuration de R1** : 
   - R1 : 

```en```

```conf t ```

```hostname R1```

```interface G0/0```

```ip address 192.168.0.1 255.255.255.0```

```no shut```

```interface G0/1```

```ip address 192.168.10.1 255.255.255.0```
```ip helper-address 192.168.0.2```

```no shut```

```router rip```

```version 2```

```network 192.168.10.0```

```network 192.168.0.0```

5. **Tester sur un PC client** :
   - Onglet *Desktop → IP Configuration*
   - Choisir **DHCP**
   - Vérifier que l’IP, le masque, la passerelle et le DNS sont attribués automatiquement

## ✅ Vérification
- Le serveur doit avoir une IP fixe (non attribuée par DHCP).
- Les clients doivent recevoir une IP comprise dans la plage définie.
- La passerelle et le DNS doivent correspondre à la configuration du pool.


