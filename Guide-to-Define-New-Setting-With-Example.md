## Step-by-Step Guide to Define New Setting With Example

### Step 1: Create the group var file

**Path:** `ansible/inventory/group_vars/group_home_shells.yml`

```yaml
group_home_shells:
  programs.fish.enable: true
  programs.bash.enable: false
```

### Step 2: Assign host to group in `hosts.ini`
```
[group_home_shells]
gc-08
```
This setup enables the Fish shell and disables Bash for the gc-08 host under the group_home_shells group.

### Step 3: Extend `MergedHostVars` Class

Update the class in the following file:

**Path:** `lx_administration/models/ansible/merged_host_vars.py`

**Modification:**

```python
group_home_shells: Optional[Dict[str, Any]] = {}
host_home_shells: Optional[Dict[str, Any]] = {}

```
### Step 4: Patch `prepare_home_config()` Method

Modify the method in the following file:

**Path:** `lx_administration/models/ansible/merged_host_vars.py`

**Patch:**

```python
"shells": deep_update(self.group_home_shells or {}, self.host_home_shells or {}),
```

### Step 5: Update Jinja2 Template

Modify the template file:

**Path:** `conf/nix-templates/homes/x86_64-linux/default.nix.j2`

**Update:**

```jinja2
{%- if shells %}
{{ render_dict(shells, "programs") }}
{%- endif %}
```
### Step 6: Load Home Shell Config in `load_home_from_file()`

Modify the function in the following file:

**Path:** `lx_administration/models/ansible/merged_host_vars.py`

**In the return statement of `load_home_from_file()`, add:**

```python
    group_home_shells=data.get("group_home_shells", {}),
    host_home_shells=data.get("host_home_shells", {}),
```
### Step 7: Run the Configuration Pipeline

From the **root directory**, run:

```bash
bnsc
```
if `bnsc` is not available, run first
```bash
direnv allow
```
Fallback:
```bash
python scripts/autoconf-pipeline.py

```
