# 🔊 PipeWire Sound Fix for CachyOS/Arch (fixsound)

This simple Zsh function provides an instant fix for the common **"Connection to the Sound Service Lost"** error encountered on Arch-based distributions (like CachyOS, Artix, Manjaro) that use **PipeWire** as their audio server.

The error is usually caused by the essential user-level service `pipewire-pulse.service` becoming **masked** or inactive after system updates.

## 🚀 Installation & Usage

### 1. Add the Function to Your Configuration

Copy and paste the entire content of the `fixsound.zsh` file into the very end of your Zsh configuration file (`~/.zshrc`).

```bash
# Open the file using nano (or your preferred editor)
nano ~/.zshrc
```

Scroll to the bottom, paste the code, then save and exit (Ctrl+O, then Enter, then Ctrl+X).

### 2. Load the Function

To make the new command available in your current terminal session, run:

```bash
source ~/.zshrc
```

If you open a new terminal, this step is not necessary as the function is loaded automatically.

### 3. Run the Fix Command

When you encounter the "Connection to the Sound Service Lost" error, simply type the command:

```bash
fixsound
```

## 📋 What the Script Does

- ✅ Checks if `pipewire-pulse.service` and `wireplumber.service` are masked
- ✅ If masked, unmasks them using `systemctl --user unmask`
- ✅ Enables services to start on future reboots using `systemctl --user enable`
- ✅ Starts the services immediately using `systemctl --user start`
- ✅ Provides clear feedback on the status of each service

## ⚠️ Troubleshooting

If you still see errors after running `fixsound`, try these steps:

### Run fixsound again
Sometimes services need a second attempt to initialize properly.

### Check for conflicts
Ensure you have not accidentally installed or enabled PulseAudio or JACK services alongside PipeWire, as this can cause service conflicts. Use your package manager to check and remove conflicting packages.

### Check logs
If the script reports a failure, check the system logs for details:

```bash
journalctl --user -xeu pipewire-pulse.service
```

## 💻 The Zsh Script File: fixsound.zsh

This file contains the final, corrected, and robust Zsh function. Place it in a file named `fixsound.zsh` in your repository or source it directly in your `~/.zshrc`.

```zsh
#!/bin/zsh
#
# PipeWire Sound Fix Script for Arch-based Distributions (e.g., CachyOS)
#
# This function checks for, unmasks, enables, and restarts essential
# user-level PipeWire and WirePlumber services that are often disabled
# or masked after updates, leading to a "Connection to the Sound Service Lost" error.
#
# Author: AlbKestrel (Sokol Saiti)

fixsound() {
    echo "--- 🔊 Starting PipeWire Audio Service Check and Repair ---"

    # Services to check: pipewire-pulse is the most common culprit when masked.
    local services=("pipewire-pulse.service" "wireplumber.service")
    local fixed_count=0

    for svc in "${services[@]}"; do
        # Use svc_status to avoid conflict with Zsh's built-in 'status' variable
        local svc_status=$(systemctl --user is-masked "$svc" 2> /dev/null)
        
        if [ "$svc_status" = "masked" ]; then
            echo "🚨 Status: $svc is MASKED."
            echo "   -> Attempting to UNMASK, ENABLE, and START..."
            
            # 1. Unmask the service
            systemctl --user unmask "$svc"
            
            # 2. Enable the service (so it starts on next boot)
            systemctl --user enable "$svc"
            
            # 3. Start the service immediately
            systemctl --user start "$svc"
            
            if [ $? -eq 0 ]; then
                echo "✅ Success: $svc unmasked, enabled, and started."
                fixed_count=$((fixed_count + 1))
            else
                echo "❌ Error: Failed to start $svc. Check logs with 'journalctl --user -xeu $svc'."
            fi
        else
            # Check if it's running even if not masked
            local active_status=$(systemctl --user is-active "$svc" 2> /dev/null)
            if [ "$active_status" != "active" ]; then
                echo "⚠️ Status: $svc is inactive/dead. Attempting to START..."
                systemctl --user start "$svc"
                if [ $? -eq 0 ]; then
                    echo "✅ Success: $svc started."
                    fixed_count=$((fixed_count + 1))
                else
                    echo "❌ Error: Failed to start inactive $svc."
                fi
            else
                echo "✔️ Status: $svc is active and running."
            fi
        fi
    done

    if [ "$fixed_count" -gt 0 ]; then
        echo "--- Repair finished. Please retest your audio now! ---"
    else
        echo "--- All essential services are running. No action taken. ---"
    fi
}

# The function is not executed here. It must be sourced in .zshrc to be available as a command.
```

## 📝 License

This script is provided as-is for fixing PipeWire audio issues on Arch-based systems.

---

**Author:** AlbKestrel (Sokol Saiti)
