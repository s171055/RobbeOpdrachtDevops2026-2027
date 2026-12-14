om op te zetten:
    1. hernoem de .env.example bestanden naar .env
    2. vul de nu .env bestanden in met de gevraagde gegevens
    3. voer voor elke service 'docker compose up -d' uit in de corresponderende map


voor authenticatie op te zetten:
    om wachtwoord hash te krijgen:
        voer 'docker exec -it caddy caddy hash-password --plaintext [insert password here]' uit in de container van de reverse proxy


de .env bestanden van elke service behalve caddy bevatten:
    TS_CERT_DOMAIN=[insert your taiscale domain here]
    TS_AUTHKEY=tskey-auth-[insert tailscale authentication key here]

de .env van Immich bevat daarbovenop ook:
    PASSWORD_POSTGRES=[insert password here]
    USER_POSTGRES=[insert username here]
    DB_POSTGRES=[insert databasename here]

Backrest heeft geen .env bestanden

de .env van Caddy bevat:
    IMMICH_ADDRESS=immich.[insert your taiscale here]
    CRAFTY_ADDRESS=crafty.[insert your taiscale here]
    DASHY_ADDRESS=dashy.[insert your taiscale here]
    DOCUMENTATION_ADDRESS=documentation.[insert your taiscale here]
    BATTLESHIP_ADDRESS=battleship.[insert your taiscale here]
    BACKREST_ADDRESS=backrest.[insert your taiscale here>]

    USERNAME='[insert your username here]'
    PASW_HASH='[insert your password hash here]'

    USERNAME_GUEST='[insert your username here]'
    PASW_HASH_GUEST='[insert your password hash here]'