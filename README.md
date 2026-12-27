# SO-ARM101 — Build Log
> This is our personal build record for assembling an SO-101 leader/follower pair and running teleoperation with LeRobot.<br>
> Original project: [TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100)

**Period:** Jul 25, 2026 – Aug 15, 2026 (motor setup → teleoperation)

---

## Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/igeoni">
        <img src="https://github.com/igeoni.png?size=200" width="100" alt="Geoni Lee"/><br/>
        <b>Geoni Lee</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/gwlim3012">
        <img src="https://github.com/gwlim3012.png?size=200" width="100" alt="Gyuwon Lim"/><br/>
        <b>Gyuwon Lim</b>
      </a>
    </td>
  </tr>
</table>

---

## Hardware

> For the full BOM, STLs and printing guide, refer to the [original README](https://github.com/TheRobotStudio/SO-ARM100#readme). For assembly, see the [LeRobot SO-101 guide](https://huggingface.co/docs/lerobot/so101).

- SO-101 follower arm with a wrist camera mount
- SO-101 leader arm with handle and trigger
- Feetech 7.4V STS3215 motors × 12 (6 per arm)
- 3D-printed frame
- Table clamps

---

## Software Setup

| | Version |
|---|---|
| OS | Ubuntu on WSL2 (Windows 11) |
| Python | 3.12 |
| LeRobot | 0.6.1 |

### Install

```bash
conda create -y -n lerobot python=3.12
conda activate lerobot
conda install ffmpeg -c conda-forge
conda install evdev -c conda-forge

git clone https://github.com/huggingface/lerobot.git
cd lerobot
pip install -e ".[core_scripts]"
pip install -e ".[feetech]"
```

### Connect the arms to WSL2

WSL2 does not see USB devices by default, so we pass them through with [usbipd-win](https://github.com/dorssel/usbipd-win). In Windows PowerShell (`bind` needs administrator):

```powershell
winget install --interactive --exact dorssel.usbipd-win
usbipd list
usbipd bind --busid <BUSID>
usbipd attach --wsl --busid <BUSID>
```

Then in WSL:

```bash
ls /dev/ttyACM*
sudo chmod 666 /dev/ttyACM0 /dev/ttyACM1
lerobot-find-port
```

> In the commands below the follower is `/dev/ttyACM0` and the leader is `/dev/ttyACM1`. Yours may be the other way round.

### Set motor IDs

```bash
lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM0
lerobot-setup-motors --teleop.type=so101_leader --teleop.port=/dev/ttyACM1
```

### Calibrate

```bash
lerobot-calibrate --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=follower
lerobot-calibrate --teleop.type=so101_leader --teleop.port=/dev/ttyACM1 --teleop.id=leader
```

### Teleoperate

```bash
lerobot-teleoperate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=follower \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=leader
```

### Teleoperate with cameras (in progress)

This is the configuration we have been trying with a top and a wrist camera:

```bash
pip install 'lerobot[viz]'
lerobot-find-cameras opencv

lerobot-teleoperate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=follower \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=leader \
  --robot.cameras='{
      top: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 25},
      wrist: {type: opencv, index_or_path: 4, width: 640, height: 480, fps: 25},
  }' \
  --display_data=true
```

---

## Troubleshooting

### Arms not visible in WSL
- Check `usbipd list` on Windows and attach the device again. The bus ID can differ depending on the USB port.

### No permission on `/dev/ttyACM*`
- Run `sudo chmod 666 /dev/ttyACM0 /dev/ttyACM1` again after reconnecting
- Or add your user to the `dialout` group: `sudo usermod -a -G dialout $USER`

### Leader and follower ports get swapped
- `ttyACM0` and `ttyACM1` are not tied to a specific arm. Check with `lerobot-find-port` before running.
- udev rules can give each arm a fixed name. Find each serial with `udevadm info -a -n /dev/ttyACM0 | grep '{serial}' -m 1`, then add to `/etc/udev/rules.d/99-serial.rules`:
  ```
  SUBSYSTEM=="tty", ATTRS{serial}=="<FOLLOWER_SERIAL>", SYMLINK+="so101_follower"
  SUBSYSTEM=="tty", ATTRS{serial}=="<LEADER_SERIAL>", SYMLINK+="so101_leader"
  ```
  ```bash
  sudo udevadm control --reload-rules
  sudo udevadm trigger
  ```

### Calibration not picked up
- Calibration files are saved per ID, so use the same `--robot.id` and `--teleop.id` for calibration and teleoperation.

---

## Photos & Video

### Final Build
<table>
  <tr>
    <td><img src="photos/final1.jpg" width="300" alt="Leader (left) and follower (right), arms extended"/></td>
    <td><img src="photos/final2.jpg" width="400" alt="Leader (left) and follower (right), arms folded"/></td>
  </tr>
</table>

Leader on the left, follower on the right.

### Teleoperation
<a href="https://www.youtube.com/shorts/rScME4HsmBU">
  <img src="photos/teleop_thumbnail.jpg" width="300" alt="SO-101 teleoperation video on YouTube"/>
</a>

▶️ [Watch the teleoperation test on YouTube](https://www.youtube.com/shorts/rScME4HsmBU)

---

## What's Next

Teleoperation is working, so next we want to collect demonstrations on a simple task and eventually train our own policy on it.
