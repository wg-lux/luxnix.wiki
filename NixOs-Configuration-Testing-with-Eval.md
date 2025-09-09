##  NixOS Configuration Evaluation Script

This repository includes a script to automatically evaluate all NixOS system configurations defined in your flake.  
It ensures your `nixosConfigurations` are syntactically correct and structurally valid — **without applying or building them**.

---

###  Script Location

```bash
tests/run-configuration-tests.sh
```
###  How to Run

From the **root directory** of your flake project, run:

```bash
./tests/run-configuration-tests.sh
```
###  What This Script Does

- Iterates over each system defined in `nixosConfigurations`
- Evaluates the full system configuration for each  
  *(but does not build or run the system)*
- Continues to the next system even if some systems fail.
- Logs any evaluation errors to:
```bash
./eval-logs/<hostname>-eval.log
```

### ⚠ Important Notes

- Nix evaluation stops at the **first fatal error** inside each system.
- To find additional errors:
  - Fix the first issue
  - Then re-run the script

