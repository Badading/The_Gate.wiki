```
#The-Gate-v0.1.9-1
#Note:
#You can edit all the text to you harts content :D
#Do not give two guis the same name, it confuses the plugin
#You can add elements to lists or change there order
#{} marks variables the brackets are replaced with the contents of the variables you can if you want remove the variables or change there order

GateDisplayText:
  - '&6Address: &3{ADDRESS}'
  - '&6World: &3{WORLD}'
  - '&6Name: &3{GATENAME}'
  - '&6Network(s): &3{NETWORK1} {NETWORK2}'
  - '&6Owner: &3{OWNER}'
  - '&6Info: &3{DESCRIPTION}'

GUIS:
  AbydosGUI:
    GUIName: '&5Abydos_Cartouche'
    Items:
      GateObjects:
        Lore: 
          - 'GateName: {GATENAME}'
          - 'World: {WORLD}'
          - 'Location: '
          - 'X: {X}'
          - 'Y: {Y}'
          - 'Z: {Z}'
          - 'Net: {NETWORK}'
          - 'Owner: {OWNER}'
          - '{DESCRIPTION}'
      NextPage: 'Next Page'
      PreviousPage: 'Previous Page'
  
  AddressAssignGUI:
    GUIName: '&5Address_Assign_GUI'
    Items:
      Address-not-allowed: 'ADDRESS NOT ALLOWED'
      Clear: 'CLEAR'
      Randomize: 'Randomize'
      CreateGate: 'CREATE GATE!'
  
  DHD_GUI:
    GUIName: '&5DHD &3{ADDRESS}'
    Items:
      Dial:
        Name: 'DIAL'
        Lore: 'Activates the Gate'
      Clear_Dial:
        Name: 'CLEAR DIAL'
        Lore: 'Clears the DHD dial'
      InfoSign1: '&6To dial use the keypad in the middle'
      InfoSign2: '&6Use the Red Button to activate'
      InfoSign3: '&6Gate created by the ancients'
      GateLocked: 'GATE IS LOCKED'
      QuickDial: 'QuickDial'
      Iris: '&6Iris'
      
  EditAllGatesGUI:
    GUIName: '&5EditGateListGUI'
    Items:
      Save: '&6Save Gate List'
      Load: '&6Load Gate List'
      Repair: '&6Repair ALL Gates'
      Remove_Armorstands:
        Name: '&6Remove ALL Gates'
        Lore: 'Only Removes Armor stands'
      Clear_Gate_List:
        Name: '&6Clear Gate List'
        Lore1: 'Removes Armor stands'
        Lore2: 'and removes the gate form the gatenetwork'
      Cut_all_gate_connections: '&6Cut all gate connections'

  EditGateGUI:
    GUIName: '&5EditGateGUI &3{ADDRESS}'
    Items:
      Unlock: '&6Unlocked'
      Lock: '&6Locked'
      Repair: '&6Repair Gate'
      Remove_Event_Horizon:
        Name: '&6RemoveEventHorizon'
        Lore1: 'Removes Armor stands'
        Lore2: 'and cuts the connection'
      Remove_Ring:
        Name: '&6RemoveRing'
        Lore: 'Only removes Armor stands'
      Remove_Gate:
        Name: '&6Remove Gate'
        Lore1: 'Removes all Armor stands'
        Lore2: 'and removes gate from list'
      Remove_DHD:
        Name: '&6Remove DHD'
        Lore: 'Will remove the dhd from the gate'
      Teleport_to_Gate: '&6Teleport to Gate'
      Open: '&6Open'
      Private: '&6Private'
      Secundary_Network: '&6Secundary Network'
      Gate_Material: '&6Gate Material'
      Reset_Material: '&6Reset to default Material'
      Set_Gate_Material: '&6Set gate material'
      Ring_Material: '&6Ring Material'
      Chevron_tip: '&6Chevron tip'
      Chevron_frame: '&6Chevron frame'
      Chevron_Light_off: '&6Chevron Light off'
      Chevron_Light_on: '&6Chevron Light on'
      Horizon_Material: '&6Horizon Material'
      AddCoOwner:
        Name: '&6Add CoOwner'
      ListCoOwner:
        Name: '&6Remove CoOwner'
      GateOwner:
        Name: '&6Gate Owner: {OWNER_NAME}'
      IrisSettings:
        Name: '&6Iris Settings'
  
  GateCrystalGUI:
    GUIName: '&5GateCrystalGUI '
    Items:
      DHDCrystal:
        Name: '&5DHDCrystal'
        Lore: '&6GateAddress:'
  
  NetworkAssignGUI:
    Primary: 'MainNetwork'
    Secundary: 'SecoundNetwork'
    GUIName: '&5{NETNAME}_AssingGUI'
    Items:
      Network: 'Network:'
      Next_Page: 'Next Page'
      Previous_Page: 'Previous Page'
   
  QuickDialGUI:
    GUIName: '&5QuickDialGUI'
    Items:
      GateObjects:
        Lore: 
          - 'GateName: {GATENAME}'
          - 'World: {WORLD}'
          - 'Location: '
          - 'X: {X}'
          - 'Y: {Y}'
          - 'Z: {Z}'
          - 'Net: {NETWORK}'
          - 'Owner: {OWNER}'
          - '{DESCRIPTION}'
      NextPage: 'Next Page'
      PreviousPage: 'Previous Page'      
    
  GateTools:
    GUIName: '&5GateToolsGUI'
    Items:
      CreateTool:
        Name: '&5GateCreator_Tool'
        Lore: '&fCreates the Gate'
      EditTool:
        Name: '&5GateEditor_Tool'
        Lore: '&fEdit the Gate'
      AbydosCartouche:
        Name: '&5Abydos Cartouche'
        Lore: '&fList of all known gate addresses'
      IDCTransmitter:
        Name: '&5IDC Transmitter'
        Lore: '&fTransmitts the Iris deactivation code thru a gate'
  
  AddCoOwner:
    GUIName: '&5Add Co-Owner: {ADDRESS}'
    Items:
      NextPage: 'Next Page'
      PreviousPage: 'Previous Page'
      BackToEditGUI: 'Back'
      Info: 
        Name: 'Info'
        Text: '&6Clicking a player head will add him to the CoOwnler list.'
  
  RemoveCoOwner:
    GUIName: '&5Remove of CoOwner: {ADDRESS}'
    Items:
      NextPage: 'Next Page'
      PreviousPage: 'Previous Page'
      BackToEditGUI: 'Back'
      Info: 
        Name: 'Info'
        Text: '&6Clicking a player head will remove him from the CoOwnler list.'
        
  SetGateOwner:
    GUIName: '&5Set Gate owner: {ADDRESS}'
    Items:
      NextPage: 'Next Page'
      PreviousPage: 'Previous Page'
      BackToEditGUI: 'Back'
      Info: 
        Name: 'Info'
        Text: '&6Clicking a player head will make him the owner of the Gate and you the one of the CoOwner(s).'

  IrisEditGUI:
    GUIName: '&5Iris Edit GUI'
    Items:
      Clear: 'CLEAR'
      CurrentIDC: '&6Current IDC: {IDC}'
      SetNewIDC: '&6Set new IDC'
      IrisMaterial: '&6Iris Material'
      SetIrisMaterial: '&6Set Iris Material'
      
  IDCTransmitter:
    GUIName: '&5IDC Transmitter'
    Items:
      Clear: 'CLEAR'
      Transmitt: 'Transmitt'
      Open: '&aIris Open'
      Opening: '&6Iris Opening'
      Closed: '&4Iris Closed'
      CodeDenied: '&8Code Denied'
       
PlayerMessages:
  FromGUI:
    AddressAssignGUI:
      Message1: '&2Gate created!'
      Message2: '&6Use the crystal to linke &9the gate &6to a &cDHD'
      Message3: '&cNOTE: &fIf you want to move the &cDHD, &fuse the &cGateCreate_Tool &fnear a Gate to get its crystal again.'
      Message4: '&cNOTE: &fGates can be &cremoved &fby using the &6editor gui.'
    
    DHD_GUI:
      Message1: '&cThis Gate is set to [Private]'
      Message2: '&6To dial the gate use &athe buttons in the middle of the screen.&6 Each button will lock a specific symbol for the &adestination&6 address.'
      Message3: '&6The gates address,&c you are currently using,&6 is beeing displayed in the DHD GUIs name'
      Message4: '&6The gate can only be activated if and only if &call 7 symbols&6 of the destination gate have been locked in.'
      Message5: '&6The Ancients were a powerfull race of gate builders. Maby one day they will return.'
      Message6: '&cYou can not dial yourselfe!'
      Message7: '&cAddress [{ADDRESS}] not found!'
      Message8: '&6The connection has been canceled'
      Message9: '&cThe connection could not be canceled'
      Message10: '&cThis Gate is set to [Private]'
      Message11: '&cThe Gate you are trying to dial is currently unavailable!'
      Message12: '&cThe Gates are not in the same network!'
      
    EditAllGatesGUI:
      Message1: 'Gate List has been loaded!'
      Message2: 'Gate: &6{ADDRESS}&f has been repaired'
      Message3: 'All Gates have been removed!'
      Message4: 'They can be repaired by using &6Repair Gate&f in the EditGateGUI or &6Repair all Gates &f in the EditGateListGUI'    
      Message5: 'All Gates connections have been cut!'
      Message6: 'All Gates have been removed form the &6Abydos cartouche!'
      Message7: 'Gate List has been Saved!'
      
    EditGateGUI:
      Message1: '&cThe selected gate could not be found!'
      Message2: 'Gate: &6{ADDRESS}&f has been Unlocked'
      Message3: 'Gate: &6{ADDRESS}&f has been Locked'
      Message4: 'Gate: &6{ADDRESS}&f has been Repaired'
      Message5: 'Gate: &6{ADDRESS}&f has been removed. It can be repaired by using &6Repair Gate&f in the EditGateGUI or &6Repair all Gates &f in the EditGateListGUI'  
      Message6: 'Gate: &6{ADDRESS}&f has been removed from the network'
      Message7: 'Gate: &6{ADDRESS}&f has been set to [Private]'
      Message8: 'Gate: &6{ADDRESS}&f has been set to [Open]'
      Message9: 'Gate: &6{ADDRESS}&f has been updated with new material'
      Message10: '&2DHD has been removed.'
     
    QuickDialGUI:
      Message1: '&cAddress [{ADDRESS}] not found!'
      Message2: '&cThis Gate is set to [Private]'
      Message3: '&cThis Gate is currenly active or is dialing a other gate'
      Message4: '&cThe Gates are not in the same network'
    
    AddCoOwner:
      Message1: '&2You where added as Co-Owner to the Gate: &6{ADDRESS}'
      Message2: '&2You added &6{PLAYER_NAME} &2as Co-Owner'
    
    RemoveCoOwner:
      Message1: '&cYou where removed as Co-Owner for the Gate: &6{ADDRESS}'
      Message2: '&2You removed &b{PLAYER_NAME} &2as Co-Owner'
    
    SetOwner:
      Message1: '&6You are now the owner of the Gate: &2{ADDRESS}'
      Message2: '&cYou are no longer owner of the Gate: &6{ADDRESS}'
      Message3: '&cPlayer has already reached the limit of owned Gates!'
      
    IrisEditGUI:
      Message1: '&6New IDC set'
      Message2: '&4IDC has to be 7 digits long'
      Message3: '&6New Iris material set'
      
  GlobalText:
    DHDBreak: '&cUnlink the DHD first before breaking it!'
    NoGateWithAddress: '&cNo Gate with address &9{ADDRESS}&c was found!'
    DescriptionSet: '&2Gate description has been set!'
    GateNameSet: '&2Gate name has been set!'
    ToManyChars: '&cThe given text is to long! Only {CHAR_AMMOUNT} characters are allowed!'
    MissingArguments: '&cSome arguments are missing!'
    NoPermission: '&cYou do not have permission to use this Command!'
    NoOwnership: '&cYou lack ownership'
    ConfigReload: 'Config reloaded!'
    GateNear: '&cThere is already another gate near by!'
    GateAmmountCap: 'You can not place any more gates!'
    LinkGate: '&6Gate &9{ADDRESS}&6 has been linked to the DHD'
    GateNotFound: '&cThe Gate &6{ADDRESS}&c is no longer in&6 the Abydos Cartouche'
    WrongDHDMaterial: '&cThe &6Gate crystal&c can only be used on a &6'
    NoGatesNearBy: '&cThere are no gates near by!'
    GateAllreadyInDatabase: '&c The Gate with the address: &6{ADDRESS}&c already exist in the database but has not yet been synchronized with the server!'   
```