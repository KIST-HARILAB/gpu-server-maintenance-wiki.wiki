Ref: [https://isaac-sim.github.io/IsaacLab/main/source/setup/installation/pip_installation.html#installing-isaac-lab](https://isaac-sim.github.io/IsaacLab/main/source/setup/installation/pip_installation.html#installing-isaac-lab)

1. Install IsaacSim

```sh
# Install IsaacSim (simulator)
conda create --name <name_of_env> python=3.10
conda activate <name_of_env>
pip install --upgrade pip
# full install ([2024.11.29] do NOT use this option!!! causes import error omni.kit.usd when running create_empty.py example)
#pip install isaacsim==<version corresponding to isaaclab version installed> --extra-index-url https://pypi.nvidia.com
# minimal install (set version for each package if required)
pip install isaacsim-rl isaacsim-replicator isaacsim-extscache-physics isaacsim-extscache-kit-sdk isaacsim-extscache-kit isaacsim-app --extra-index-url https://pypi.nvidia.com
```

2. Install IsaacLab

```sh
# Install IsaacLab (learning algorithm)
git clone https://github.com/isaac-sim/IsaacLab
cd IsaacLab
# must create conda env beforehand! do not rely on isaacsim.sh --conda option!
conda activate <name_of_env>
# install script provided by isaaclab
./isaaclab.sh --install
```

3. Misc.

```sh
conda activate <name_of_env>
pip install gymnasium==0.29.0
```

4. Verify installation

```sh
python source/standalone/tutorials/00_sim/create_empty.py
```