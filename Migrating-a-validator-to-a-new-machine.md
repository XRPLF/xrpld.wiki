When doing hardware and OS upgrades, consider the following.

1. Back up important files:
  - wallet.db
  - rippled.cfg
  - validators.txt
  - Depending on how your validation private keys were generated, you may have a master seed file in `/root/.rippled/`. That seed file should be stored securely offline with backups. It is required to generate/update the validation token.
2. Consider using `nudb`.