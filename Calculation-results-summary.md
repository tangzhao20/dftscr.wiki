**Script:** [out.py](https://github.com/tangzhao20/dftscr/blob/main/src/out.py)  

This script summarizes the calculation results, including structural parameters, total energy, and magnetic properties:  
```bash
python3 out.py package [prop1 prop2 ...]
```

**Supported formats:** VASP, QE  

**VASP inputs:** CONTCAR, OUTCAR  
**QE input:** \*.xml  

If no property arguments are provided, the script prints a formatted summary of all properties. If one or more property names (`prop1`, `prop2`, ...) are specified, the script outputs only the requested values in a single space-separated line.

**Available properties:**  

| Property | Description | Unit |
| :--- | :--- | :--- |
| `a`, `b`, `c` | Lattice parameters | Å |
| `alpha`, `beta`, `gamma` | Lattice angles | deg |
| `volume` | Unit cell volume | Å<sup>3</sup> |
| `toten` | Total energy | eV |
| `toten_per_atom` | Total energy per atom | eV/atom |
| `mag` | Total magnetic moment | *μ*<sub>B</sub> |
| `js` | Saturation magnetic polarization | T |
