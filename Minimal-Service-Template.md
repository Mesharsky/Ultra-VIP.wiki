```keyvalues
        ////////////////////////////////
        // VIP
        ////////////////////////////////
        
        "VIP"
        {
            "Main Configuration"
            {
                "service_enabled"       "1"
                "priority"              "20"

                "flag"                  "o"
                "override"              "sm_vip_override"

                "chat_tag"              "{orange}[VIP]{default}"
                "chat_name_color"       "{teamcolor}"
                "chat_message_color"    "{default}"

                "scoreboard_tag"        "[VIP]"

                "allow_during_warmup"   "0"

                "SteamID Access"
                {
                }
            }

            "Player Spawn Bonuses"
            {
                "player_hp"                 "102"
                "player_hp_round"           "1"
                "player_max_hp"             "110"

                "player_vest"               "1"
                "player_vest_value"         "100"
                "player_vest_round"         "2"

                "player_helmet"             "1"
                "player_helmet_round"       "2"

                "player_defuser"            "1"
                "player_defuser_round"      "1"
            }

            "Grenades On Spawn"
            {
                "strip_grenades"        "0"

                "he_amount"             "1"
                "he_round"              "1"

                "flash_amount"          "1"
                "flash_round"           "1"

                "smoke_amount"          "1"
                "smoke_round"           "1"

                "decoy_amount"          "0"
                "decoy_round"           "1"

                "molotov_amount"        "0"
                "molotov_round"         "1"

                "healthshot_amount"     "0"
                "healthshot_round"      "1"

                "tag_amount"            "0"
                "tag_round"             "1"

                "snowball_amount"       "0"
                "snowball_round"        "1"

                "breachcharge_amount"   "0"
                "breachcharge_round"    "1"

                "bumpmine_amount"       "0"
                "bumpmine_round"        "1"
            }

            "Special Bonuses"
            {
                "player_extra_jumps"                "1"
                "player_extra_jump_height"          "250.0"
                "player_extra_jumps_round"          "1"
                "player_extra_jumps_falldamage"     "1"

                "player_shield"                     "0"
                "player_shield_round"               "1"

                "player_gravity"                    "1.0"
                "player_gravity_round"              "1"

                "player_speed"                      "1.0"
                "player_speed_round"                "1"

                "player_visibility"                 "255"
                "player_visibility_round"           "1"

                "player_respawn_percent"            "0"
                "player_respawn_round"              "1"
                "player_respawn_notify"             "0"

                "player_fall_damage_percent"        "100"
                "player_fall_damage_round"          "1"

                "player_attack_damage"              "100"
                "player_attack_damage_round"        "1"

                "player_damage_resist"              "0"
                "player_damage_resist_round"        "1"

                "player_unlimited_ammo"             "0"
                "player_unlimited_ammo_round"       "1"

                "player_no_recoil"                  "0"
                "player_no_recoil_round"            "1"
            }

            "Events Bonuses"
            {
                "Money"
                {
                    "spawn_bonus"               "0"
                    "spawn_bonus_round"         "1"
                    "spawn_bonus_chat"          "0"

                    "kill_bonus"                "0"
                    "kill_bonus_round"          "1"
                    "kill_bonus_chat"           "0"

                    "assist_bonus"              "0"
                    "assist_bonus_round"        "1"
                    "assist_bonus_chat"         "0"

                    "headshot_bonus"            "0"
                    "headshot_bonus_round"      "1"
                    "headshot_bonus_chat"       "0"

                    "knife_bonus"               "0"
                    "knife_bonus_round"         "1"
                    "knife_bonus_chat"          "0"

                    "zeus_bonus"                "0"
                    "zeus_bonus_round"          "1"
                    "zeus_bonus_chat"           "0"

                    "grenade_bonus"             "0"
                    "grenade_bonus_round"       "1"
                    "grenade_bonus_chat"        "0"

                    "mvp_bonus"                 "0"
                    "mvp_bonus_round"           "1"
                    "mvp_bonus_chat"            "0"

                    "noscope_bonus"             "0"
                    "noscope_bonus_round"       "1"
                    "noscope_bonus_chat"        "0"

                    "hostage_bonus"             "0"
                    "hostage_bonus_round"       "1"
                    "hostage_bonus_chat"        "0"

                    "bomb_planted_bonus"        "0"
                    "bomb_planted_bonus_round"  "1"
                    "bomb_planted_bonus_chat"   "0"

                    "bomb_defused_bonus"        "0"
                    "bomb_defused_bonus_round"  "1"
                    "bomb_defused_bonus_chat"   "0"
                }

                "Bonus Health"
                {
                    "kill_hp_bonus"             "0"
                    "kill_hp_bonus_round"       "1"
                    "kill_hp_bonus_chat"        "0"

                    "assist_hp_bonus"           "0"
                    "assist_hp_bonus_round"     "1"
                    "assist_hp_bonus_chat"      "0"

                    "headshot_hp_bonus"         "0"
                    "headshot_hp_bonus_round"   "1"
                    "headshot_hp_bonus_chat"    "0"

                    "knife_hp_bonus"            "0"
                    "knife_hp_bonus_round"      "1"
                    "knife_hp_bonus_chat"       "0"

                    "zeus_hp_bonus"             "0"
                    "zeus_hp_bonus_round"       "1"
                    "zeus_hp_bonus_chat"        "0"

                    "grenade_hp_bonus"          "0"
                    "grenade_hp_bonus_round"    "1"
                    "grenade_hp_bonus_chat"     "0"

                    "noscope_hp_bonus"          "0"
                    "noscope_hp_bonus_round"    "1"
                    "noscope_hp_bonus_chat"     "0"
                }
            }

            "Welcome and Leave Messages"
            {
                "Chat"
                {
                    "chat_join_msg_enable"  "1"
                    "chat_join_msg"         "{SERVICE} - {orange}{NAME} {default}just joined the server"

                    "chat_leave_msg_enable" "1"
                    "chat_leave_msg"        "{SERVICE} - {orange}{NAME} {default} just left the server"
                }
                "Hud"
                {
                    "hud_join_msg_enable"   "1"
                    "hud_join_msg"          "{SERVICE} {NAME} just joined the server"

                    "hud_leave_msg_enable"  "1"
                    "hud_leave_msg"         "{SERVICE} {NAME} just left the server"

                    "hud_position_x"        "-1.0"
                    "hud_position_y"        "-0.7"
                    "hud_color_red"         "243"
                    "hud_color_green"       "200"
                    "hud_color_blue"        "36"
                }
            }

            "Advanced Weapons Menu"
            {
                "menu_display_time"           "30"
                "menu_block_outside_buyzone"  "1"

                "Rifles"
                {
                    "rifles_menu_enabled"       "1"
                    "rifles_menu_round"         "3"

                    "➣ AK-47"
                    {
                        "weapon_entity"     "weapon_ak47"
                        "team"              "T"
                        "price"             "0"
                    }
                }

                "Pistols"
                {
                    "pistols_menu_enabled"      "1"
                    "pistols_menu_round"        "1"

                    "➣ DEAGLE"
                    {
                        "weapon_entity"     "weapon_deagle"
                        "team"              ""
                        "price"             "0"
                    }
                }
            }
        }

        ////////////////////////////////
        // END OF VIP SETTINGS
        ////////////////////////////////
```