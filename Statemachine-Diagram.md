![PlantUML State Diagram](https://www.plantuml.com/plantuml/svg/dLHDJp8n4BxlhnWk7Dw4DtWp7Wo9qSG3NlIayR2XuxQnsvAsAwBP_swpb5rsIg612w7pV4o7FhEmhZIkgIKykz8XBCiL5meBBXW2rckt1OPsPSJQ2QqAkoebmjNyUWuRmHml2jlHdhIfImc_1VZFuT5IA56B7sIXDjGjrnjrSDgIEXUCOGne8uk7HahV8Q8wxa7hQJS29RxT5xtLR7ORjt437_sFU-NG80ja0lHigZWcVmk7h7CEy_ACqAi7rhgn-694LQ5vrGg35qodCB7ed52L_Q-Lt0wMAIcktITkTqxXqDS3CdRg6Zjjb52AZSWyo7-MDCzL8APTbJAeJ7gs6HBKjTs7v55zeN5z5CQ7Pu92kEadd0IsHqopevFldwJGA96RXp3rfnbnYg4ZXREHeXFpP3Biz3Eua1xSCzdqsOxGHE1qj68VKikuxeMIz18f1IgVCSNB5OTe3WpcbVfzx37xnNR7IrNjbbs_wqJ72YqLWG8mQzO73_2unYGXKhpzUmy2OLUce42XaM4ila35cbh-0G00)

<!--
....
    @startuml State Machine
    hide empty description
    scale 1080 width

    [*] --> shown

    state Normal {
        state NormalMinimized {
            state shown {
            }
            state hidden {
            }
        }
        state NormalFullscreen {
            state shownFullscreen {
            }
            state hiddenFullscreen {
            }
        }

        NormalMinimized --> NormalFullscreen : fullscreenEntered
        NormalFullscreen --> NormalMinimized : fullscreenExited

        shown --> hidden : mouseTriggerZoneEntered && !settings.onlyFullscreen
        shown --> hidden : hotkey

        hidden --> shown : mouseTriggerZoneExited && !settings.onlyFullscreen
        hidden --> shown : hotkey

        hiddenFullscreen --> shownFullscreen : mouseTriggerZoneExited
        hiddenFullscreen --> shownFullscreen : hotkey

        shownFullscreen --> hiddenFullscreen : mouseTriggerZoneEntered
        shownFullscreen --> hiddenFullscreen : hotkey
    }

    state Inverted {
        state InvertedMinimized {
            state shownInverted {
            }
            state hiddenInverted {
            }
        }
        state InvertedFullscreen {
            state shownFullscreenInverted {
            }
            state hiddenFullscreenInverted {
            }
        }

        InvertedMinimized --> InvertedFullscreen : fullscreenEntered
        InvertedFullscreen --> InvertedMinimized : fullscreenExited

        hiddenInverted --> shownInverted : mouseTriggerZoneEntered
        hiddenInverted --> shownInverted : mouseTriggerZoneExited
        hiddenInverted --> shownInverted : hotkey

        shownInverted --> hiddenInverted : hotkey

        hiddenFullscreenInverted --> shownFullscreenInverted : mouseTriggerZoneEntered
        hiddenFullscreenInverted --> shownFullscreenInverted : hotkey

        shownFullscreenInverted --> hiddenFullscreenInverted : mouseTriggerZoneExited
        shownFullscreenInverted --> hiddenFullscreenInverted : hotkey
    }

    Inverted --> Normal : settingsChanged && settings.invertTrigger
    Normal --> Inverted : settingsChanged && !settings.invertTrigger


    [*] --> Fullscreen

    state Fullscreen {
    }
    Fullscreen : showControls()

    state Minimized {
    }
    Minimized : hideControls()

    Fullscreen --> Minimized : fullscreenEntered
    Minimized --> Fullscreen : fullscreenExited

    @enduml
-->