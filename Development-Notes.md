# Development Notes

## Styling Primary Toolbarbuttons

    Here's how we handle rules for primary toolbarbutton image regions.
    
    General principles:
    
    - We have six major groups of rules:
      1 - 24px in the navbar and navbar overflow popup, only when [nightlaunch-iconsize="large"]
      2 - 16px in all toolbars, including the navbar
      3 - 24px when in the live menupanel
      4 - 24px when customizing, either in the synthetic menupanel or in the palette
      5 - primary toolbarbuttons as generic widgets
      6 - special cases
    - Some items exist only in the navbar, so we provide rules for those only in that group.
    - Some items have extra state (starred, checked, see the Bookmarks Menu Button).  If so:
      - Handle the extra image region with the group for the UI location and icon size
      - Handle other non-image styling in the "Special-cased TBB" section
    
    Protypical ruleset for 24px tbb in the nav bar and nav bar overflow popup, only when [nightlaunch-iconsize="large"]:
    
        [1,6]        #nav-bar[nightlaunch-iconsize="large"] #characterencoding-button,
        [7,6]        #widget-overflow[nightlaunch-iconsize="large"] #characterencoding-button {
        [2]            list-style-image: url("chrome://browser/skin/Toolbar-australis.png");
        [3]            -moz-image-region: rect(0px 432px 24px 408px);
                     }
        [1,4]        #nav-bar[nightlaunch-iconsize="large"] #characterencoding-button:hover,
        [7,4]        #widget-overflow[nightlaunch-iconsize="large"] #characterencoding-button:hover {
        [3]            -moz-image-region: rect(24px 432px 48px 408px);
                     }
        [1,4,5,6]    #main-window:not([customizing="true"]) #nav-bar[nightlaunch-iconsize="large"] #characterencoding-button[disabled="true"],
        [7,4,5,6]    #main-window:not([customizing="true"]) #widget-overflow[nightlaunch-iconsize="large"] #characterencoding-button[disabled="true"] {
        [3]            -moz-image-region: rect(48px 432px 72px 408px);
                     }
    
        - [1] explicitly reference #nav-bar
        - [2] reassert icon source
        - [3] always use 24px icons
        - [4] also show hover and disabled state
        - [5] never show disabled during customization
        - [6] explicitly reference [nightlaunch-iconsize="large"] so these only apply when set to use large icons in the nav bar
        - [7] explicitly reference #widget-overflow
    
    Prototypical ruleset for 16px tbb in all toolbars, including the navbar:
    
                     #feed-button {
        [1]            list-style-image: url("chrome://browser/skin/Toolbar-australis-small.png");
        [2]            -moz-image-region: rect(0px, 256px, 16px, 240px);
                     }
        [3]          #feed-button:hover {
        [2]            -moz-image-region: rect(16px, 256px, 32px, 240px);
                     }
        [3,4]        #main-window:not([customizing]) #feed-button[disabled="true"] {
        [2]            -moz-image-region: rect(32px, 256px, 48px, 240px);
                     }
    
    - [1] reassert icon source
    - [2] always use 16px icons
    - [3] also show hover and disabled state
    - [4] never show disabled during customization
    
    Prototypical ruleset for 24px primary toolbar buttons in the popup menupanel:
    
        [1,5]        #main-window:not([customizing="true"]) #PanelUI-contents > #home-button {
        [2]            list-style-image: url("chrome://browser/skin/Toolbar-australis.png");
        [3]            -moz-image-region: rect(0px 168px 24px 144px);
                     }
        [1,4,5]      #main-window:not([customizing="true"]) #PanelUI-contents > #home-button:hover {
        [3]            -moz-image-region: rect(24px 168px 48px 144px);
                     }
        [1,4,5]      #main-window:not([customizing="true"]) #PanelUI-contents > #home-button[disabled="true"] {
        [3]            -moz-image-region: rect(48px 168px 72px 144px);
                     }
    
        - [1] explicitly reference #PanelUI-contents
        - [2] reassert icon source
        - [3] always use 24px icons
        - [4] also show hover and disabled state
        - [5] none of these rules apply during customization
    
    Prototypical ruleset for 24px primary toolbar buttons in the popup menupanel and palette while customizing:
    
        [1]          #customization-panelHolder #home-button,
        [1]          #customization-palette #home-button {
        [2]            list-style-image: url("chrome://browser/skin/Toolbar-australis.png");
        [3]            -moz-image-region: rect(0px 168px 24px 144px);
        [4]          }
    
        - [1] explicitly reference customization-specific locations
        - [2] reassert icon source
        - [3] always use 24px icons
        - [4] manifest neither hovered nor disabled when customizing
    
