# nixos

nixos-config/
├── flake.nix                         # Déclare les inputs et assemble les nixosConfigurations
├── flake.lock                        # Généré automatiquement (hashs des commits Git)
├── hosts/                            # Configuration propre à chaque machine physique/VM
│   ├── workstation/
│   │   ├── default.nix               # Point d'entrée de l'hôte (imports + options activées)
│   │   └── hardware-configuration.nix # Généré par nixos-generate-config (UUIDs, noyau, initrd)
│   └── server-01/
│       ├── default.nix
│       └── hardware-configuration.nix
└── modules/                          # Catalogue de fonctionnalités activables à la demande
    ├── default.nix                   # Agrégateur : importe tous les sous-modules ci-dessous
    ├── core/
    │   └── default.nix               # Socle commun actif par défaut (Nix, boot, SSH, réseau)
    ├── desktop/
    │   ├── default.nix               # Point d'entrée desktop (expose myNix.desktop.enable)
    │   ├── wayland.nix               # Compositeur, portails XDG, polices
    │   └── audio.nix                 # PipeWire, WirePlumber, rtkit
    └── services/
        ├── default.nix               # Point d'entrée services
        ├── docker.nix                # Expose myNix.services.docker.enable
        └── caddy.nix                 # Expose myNix.services.caddy.enable