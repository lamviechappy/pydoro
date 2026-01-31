pyinstaller --noconfirm --onedir \
            --name "PydoroMagic" \
            --collect-all pydoro \
            /Volumes/SSD256/dev-projects/pydoro/pydoro/pydoro_tui.py



pyinstaller --noconfirm --onedir \
    --name "PydoroPro" \
    --icon "/Volumes/SSD256/dev-projects/pydoro/images/pydoro.icns" \
    --collect-all pydoro \
    /Volumes/SSD256/dev-projects/pydoro/pydoro/pydoro_tui.py
