# Copyright 2023-2025 DreamWorks Animation LLC
# SPDX-License-Identifier: Apache-2.0

option(MOONRAY_GUI_BUILD_QT "Build the Qt viewer when Qt 5 is found (the imgui viewer is then moonray_gui_v2)" ON)

# find QT if using moonray_gui
if(MOONRAY_GUI_BUILD_QT)
    find_package(Qt5
        COMPONENTS
            Core
            Gui
            OpenGL)
endif()

if(Qt5_FOUND AND MOONRAY_GUI_BUILD_QT)
    add_subdirectory(moonray_gui)
endif()

add_subdirectory(moonray_gui_v2)
