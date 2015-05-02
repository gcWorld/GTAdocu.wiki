(AUDIO::_0x5C57B85D)

# Parameters
Any Ped, char *Speech, int SpeechType


### char *Speech

**Taxi related**

        sub_21CD(A_0, "TAXID_WHERE_TO", 7);
	Line 893:             sub_21CD(A_0, "TAXID_BEGIN_JOURNEY", 7);
	Line 898:             sub_21CD(A_0, "TAXID_BANTER", 24);
	Line 903:             sub_21CD(A_0, "TAXID_ARRIVE_AT_DEST", 7);
	Line 908:             sub_21CD(A_0, "TAXID_CLOSE_AS_POSS", 7);
	Line 913:             sub_21CD(A_0, "TAXID_NO_MONEY", 7);
	Line 928:                     sub_21CD(PLAYER::PLAYER_PED_ID(), "TAXI_CHANGE_DEST", 7);
	Line 946:                 sub_21CD(A_0, "TAXID_CHANGE_DEST", 7);
	Line 951:                 sub_21CD(A_0, "TAXID_RUN_AWAY", 7);
	Line 956:                 sub_21CD(A_0, "TAXID_GET_OUT_EARLY", 7);
	Line 961:                 sub_21CD(A_0, "TAXID_TRASHED", 7);
	Line 968:                     sub_21CD(A_0, "TAXID_AFFORD_PART_JOURNEY", 7);
	Line 975:                 sub_21CD(A_0, "TAXID_TAKE_FIRST_CAB", 7);
	Line 997:                         sub_21CD(PLAYER::PLAYER_PED_ID(), "TAXI_STEP_ON_IT", 7);
	Line 1007:                     sub_21CD(A_0, "TAXID_SPEED_UP", 7);
	Line 1019:                         sub_21CD(PLAYER::PLAYER_PED_ID(), "THANKS", 7);
	Line 1048:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_VIBE", 7);
	Line 1051:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_LRR", 7);
	Line 1054:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_JNR", 7);
	Line 1057:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_MASSIVEB", 7);
	Line 1060:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_K109", 7);
	Line 1063:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_WKTT", 7);
	Line 1066:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_LCHC", 7);
	Line 1069:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_JOURNEY", 7);
	Line 1072:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_FUSION", 7);
	Line 1075:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_BEAT", 7);
	Line 1078:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_BROKER", 7);
	Line 1081:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_VLADIVOSTOK", 7);
	Line 1084:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_PLR", 7);
	Line 1087:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_SANJUAN", 7);
	Line 1090:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_FRANCOIS", 7);
	Line 1093:                             sub_21CD(PLAYER::PLAYER_PED_ID(), "RADIO_REQ_CLASSICS", 7);

### int SpeechType

        case 0:
            return "SPEECH_PARAMS_STANDARD";
        case 1:
            return "SPEECH_PARAMS_ALLOW_REPEAT";
        case 2:
            return "SPEECH_PARAMS_BEAT";
        case 3:
            return "SPEECH_PARAMS_FORCE";
        case 4:
            return "SPEECH_PARAMS_FORCE_FRONTEND";
        case 5:
            return "SPEECH_PARAMS_FORCE_NO_REPEAT_FRONTEND";
        case 6:
            return "SPEECH_PARAMS_FORCE_NORMAL";
        case 7:
            return "SPEECH_PARAMS_FORCE_NORMAL_CLEAR";
        case 8:
            return "SPEECH_PARAMS_FORCE_NORMAL_CRITICAL";
        case 9:
            return "SPEECH_PARAMS_FORCE_SHOUTED";
        case 10:
            return "SPEECH_PARAMS_FORCE_SHOUTED_CLEAR";
        case 11:
            return "SPEECH_PARAMS_FORCE_SHOUTED_CRITICAL";
        case 12:
            return "SPEECH_PARAMS_FORCE_PRELOAD_ONLY";
        case 13:
            return "SPEECH_PARAMS_MEGAPHONE";
        case 14:
            return "SPEECH_PARAMS_HELI";
        case 15:
            return "SPEECH_PARAMS_FORCE_MEGAPHONE";
        case 16:
            return "SPEECH_PARAMS_FORCE_HELI";
        case 17:
            return "SPEECH_PARAMS_INTERRUPT";
        case 18:
            return "SPEECH_PARAMS_INTERRUPT_SHOUTED";
        case 19:
            return "SPEECH_PARAMS_INTERRUPT_SHOUTED_CLEAR";
        case 20:
            return "SPEECH_PARAMS_INTERRUPT_SHOUTED_CRITICAL";
        case 21:
            return "SPEECH_PARAMS_INTERRUPT_NO_FORCE";
        case 22:
            return "SPEECH_PARAMS_INTERRUPT_FRONTEND";
        case 23:
            return "SPEECH_PARAMS_INTERRUPT_NO_FORCE_FRONTEND";
        case 24:
            return "SPEECH_PARAMS_ADD_BLIP";
        case 25:
            return "SPEECH_PARAMS_ADD_BLIP_ALLOW_REPEAT";
        case 26:
            return "SPEECH_PARAMS_ADD_BLIP_FORCE";
        case 27:
            return "SPEECH_PARAMS_ADD_BLIP_SHOUTED";
        case 28:
            return "SPEECH_PARAMS_ADD_BLIP_SHOUTED_FORCE";
        case 29:
            return "SPEECH_PARAMS_ADD_BLIP_INTERRUPT";
        case 30:
            return "SPEECH_PARAMS_ADD_BLIP_INTERRUPT_FORCE";
        case 31:
            return "SPEECH_PARAMS_FORCE_PRELOAD_ONLY_SHOUTED";
        case 32:
            return "SPEECH_PARAMS_FORCE_PRELOAD_ONLY_SHOUTED_CLEAR";
        case 33:
            return "SPEECH_PARAMS_FORCE_PRELOAD_ONLY_SHOUTED_CRITICAL";
        case 34:
            return "SPEECH_PARAMS_SHOUTED";
        case 35:
            return "SPEECH_PARAMS_SHOUTED_CLEAR";
        case 36:
            return "SPEECH_PARAMS_SHOUTED_CRITICAL";