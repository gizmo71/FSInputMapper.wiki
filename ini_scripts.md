# Outputs

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<MobiflightConnector>
  <outputs>
    <config guid="50f84b56-941f-4770-9fbb-62dc090be4f2">
      <active>true</active>
      <description>Heading</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_HEADING_DIAL)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Heading Value" />
        <preconditions>
          <precondition type="config" active="true" ref="3b10b6bd-dcac-4794-b3fe-2277b06dd740" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="e6899dbb-c1dc-4236-a611-4c89708cb1b0">
      <active>true</active>
      <description>Speed</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_AIRSPEED_DIAL)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Speed Value" />
        <preconditions>
          <precondition type="config" active="true" ref="f0846b1e-547f-4590-a15b-33730b4fb53b" operand="=" value="0" logic="and" />
          <precondition type="config" active="true" ref="2352a387-f876-44e5-a7c0-5aa5542413fb" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="162065f9-08a9-46a0-a3ac-af03aa4f958d">
      <active>true</active>
      <description>Mach</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_AIRSPEED_DIAL)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="Round($, 2)" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Mach Value" />
        <preconditions>
          <precondition type="config" active="true" ref="2352a387-f876-44e5-a7c0-5aa5542413fb" operand="=" value="1" logic="and" />
          <precondition type="config" active="true" ref="f0846b1e-547f-4590-a15b-33730b4fb53b" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="2e8c7e43-360f-4609-a207-456c74905965">
      <active>true</active>
      <description>Altitude</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_ALTITUDE_DIAL)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Altitude Value" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="4f622f53-a3b3-4f32-995f-709f8994cd0b">
      <active>true</active>
      <description>V/S</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_VVI_DIAL)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="VS Value" />
        <preconditions>
          <precondition type="config" active="true" ref="d8eab421-1620-4ae5-9b91-11ad16d777fd" operand="=" value="0" logic="and" />
          <precondition type="config" active="true" ref="b32a63f9-531f-469c-aa25-b74d97cc2831" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="e18cf90a-3737-4ce8-ab93-e2710ce924ea">
      <active>true</active>
      <description>FPA</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FPA_DIAL)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="FPA Value" />
        <preconditions>
          <precondition type="config" active="true" ref="b32a63f9-531f-469c-aa25-b74d97cc2831" operand="=" value="1" logic="and" />
          <precondition type="config" active="true" ref="d8eab421-1620-4ae5-9b91-11ad16d777fd" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="2352a387-f876-44e5-a7c0-5aa5542413fb">
      <active>true</active>
      <description>MACH MODE</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_AIRSPEED_IS_MACH)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Mach Mode On/Off" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="b32a63f9-531f-469c-aa25-b74d97cc2831">
      <active>true</active>
      <description>TRK FPA MODE</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_TRACK_FPA_STATE)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="TRK Mode On/Off" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="5ac994a9-9a73-4cc0-bc96-6b5a1d1268fd">
      <active>true</active>
      <description>Left EFIS Baro inHg</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:XMLVAR_Baro_Selector_HPA_1)" UUID="0796672b-b6f8-4651-b7fa-f89a3038dd0e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if($ = 1, 0, 1)" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="inHg Mode On/Off Left" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="a9731654-2b22-4707-a221-690e2527de83">
      <active>true</active>
      <description>Left EFIS Baro Std</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:XMLVAR_BARO1_MODE)" UUID="0796672b-b6f8-4651-b7fa-f89a3038dd0e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if($ = 3, 1, 0)" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="STD Mode On/Off Left" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="da214f96-fe1f-403d-945f-d167d8b8baa3">
      <active>true</active>
      <description>Right EFIS Baro inHg</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:XMLVAR_Baro_Selector_HPA_2)" UUID="0796672b-b6f8-4651-b7fa-f89a3038dd0e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if($ = 1, 0, 1)" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="inHg Mode On/Off Right" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="4c30c595-1f66-46f4-aac7-dc3089e0b3f6">
      <active>true</active>
      <description>Right EFIS Baro Std</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:XMLVAR_BARO2_MODE)" UUID="0796672b-b6f8-4651-b7fa-f89a3038dd0e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if($ = 3, 1, 0)" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="STD Mode On/Off Right" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="35a26561-e164-4f70-b002-a7b93d85b0ae">
      <active>true</active>
      <description>Left EFIS Baro hPa</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(A:KOHLSMAN SETTING HG, Number) 100 / near" UUID="6a967ca0-889a-4841-8244-7aae9c214407" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="hPa Value Left" />
        <preconditions>
          <precondition type="config" active="true" ref="5ac994a9-9a73-4cc0-bc96-6b5a1d1268fd" operand="=" value="0" logic="and" />
          <precondition type="config" active="true" ref="a9731654-2b22-4707-a221-690e2527de83" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="2e06b5be-032e-4551-818b-a389119329d4">
      <active>true</active>
      <description>Left EFIS Baro inHg</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(A:KOHLSMAN SETTING HG, Number) 33.866 / near" UUID="ca26c5cf-f9a9-46cd-9e47-1d50f9c03fe8" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="inHg Value Left" />
        <preconditions>
          <precondition type="config" active="true" ref="5ac994a9-9a73-4cc0-bc96-6b5a1d1268fd" operand="=" value="1" logic="and" />
          <precondition type="config" active="true" ref="a9731654-2b22-4707-a221-690e2527de83" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="24ee7981-4ff9-4752-bc17-772282e42d51">
      <active>true</active>
      <description>Right EFIS Baro hPa</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(A:KOHLSMAN SETTING HG:2, Number) 100 / near" UUID="6a967ca0-889a-4841-8244-7aae9c214407" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="hPa Value Right" />
        <preconditions>
          <precondition type="config" active="true" ref="da214f96-fe1f-403d-945f-d167d8b8baa3" operand="=" value="0" logic="and" />
          <precondition type="config" active="true" ref="4c30c595-1f66-46f4-aac7-dc3089e0b3f6" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="d73639a3-14bc-425f-acef-a14937651938">
      <active>true</active>
      <description>Right EFIS Baro inHg</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(A:KOHLSMAN SETTING HG:2, Number) 33.866 / near" UUID="ca26c5cf-f9a9-46cd-9e47-1d50f9c03fe8" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="inHg Value Right" />
        <preconditions>
          <precondition type="config" active="true" ref="da214f96-fe1f-403d-945f-d167d8b8baa3" operand="=" value="1" logic="and" />
          <precondition type="config" active="true" ref="4c30c595-1f66-46f4-aac7-dc3089e0b3f6" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="650eabd7-7cb6-48a5-9fdf-9eda13497678">
      <active>true</active>
      <description>Heading Dot</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FCU_HDG_DOT)" UUID="-" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Heading Dot" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="3b10b6bd-dcac-4794-b3fe-2277b06dd740">
      <active>true</active>
      <description>Heading --</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FCU_HDG_DASHED)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Heading Dashes On/Off" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="cefe1c10-85f1-4e80-b510-970c60e164bd">
      <active>true</active>
      <description>Altitude Dot</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FCU_ALT_DOT)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Altitude Dot" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="d8eab421-1620-4ae5-9b91-11ad16d777fd">
      <active>true</active>
      <description>VS --</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FCU_VS_DASHED)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="VS Dashes On/Off" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="d58e6606-4068-494c-badd-97f86aa2876b">
      <active>true</active>
      <description>Speed Dot</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FCU_SPD_DOT)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Speed Dot" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="f0846b1e-547f-4590-a15b-33730b4fb53b">
      <active>true</active>
      <description>Speed --</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FCU_SPD_DASHED)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Speed Dashes On/Off" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="20b621cf-f043-4385-849e-27ff113b8e06">
      <active>true</active>
      <description>LOC</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_MCU_LOC_LIGHT)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="LOC" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="627f1a30-4c17-452a-b4e5-3d97a7df701a">
      <active>true</active>
      <description>APPR</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_MCU_LAND_LIGHT)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="APPR" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="1ef19491-ac9c-4b99-a105-5c6a229f2e81">
      <active>true</active>
      <description>AP1</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_ap1_on)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="AP1" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="11d0f98e-0348-43e1-9393-5e7183fa4960">
      <active>true</active>
      <description>AP2</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_ap2_on)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="AP2" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="df8d1515-3fb3-40ae-af56-96a54d012902">
      <active>true</active>
      <description>ATHR</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_ATHR_LIGHT)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="ATHR" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="dec75320-be56-42ed-8d4e-5f12bb259c1c">
      <active>true</active>
      <description>EFIS-L FD</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FD1_ON)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="FD Left" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="29adc286-6b13-45be-a6fc-23a7aaee1a4d">
      <active>true</active>
      <description>EFIS-R FD</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_FD2_ON)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="FD Right" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="5b297b6c-0e6e-4164-a163-5a5c6be9b4dc">
      <active>true</active>
      <description>EFIS-L LS</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_LS_CAPTAIN)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="LS Left" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="da94f529-f65a-497c-93a2-e15cfc0677ed">
      <active>true</active>
      <description>EFIS-R LS</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_LS_FO)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="LS Right" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="ddbbb311-135f-4727-9bf8-c4c8c0a6074f">
      <active>true</active>
      <description>EFIS-L CSTR</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_CONSTRAINTS)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="CSTR Left" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="d2df72d6-3514-4864-bac3-0380a6ca1a4a">
      <active>true</active>
      <description>EFIS-R CSTR</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_CONSTRAINTS2)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="CSTR Right" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="d953ca8e-0ad5-49d7-a811-98e5a64e94c9">
      <active>true</active>
      <description>EFIS-L WPT</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_FIXES)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="WPT Left" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="7e2e7770-d181-46a9-b17e-045f8ae6b209">
      <active>true</active>
      <description>EFIS-R WPT</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_FIXES2)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="WPT Right" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="ab31972d-5667-4c7b-a59a-8779250ba854">
      <active>true</active>
      <description>EFIS-L VOR.D</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_VORS)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="VORD Left" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="64a6dba5-79c3-4860-b004-9a98d95537f5">
      <active>true</active>
      <description>EFIS-R VOR.D</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_VORS2)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="VORD Right" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="d1d8674a-cb55-4c48-9bf0-89983c6e7154">
      <active>true</active>
      <description>EFIS-L NDB</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_NDBS)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="NDB Left" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="f234d56b-bd8c-4d14-8553-6af68dc58b51">
      <active>true</active>
      <description>EFIS-R NDB</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_NDBS2)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="NDB Right" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="4271cea7-f55e-4414-ae05-6f2cf17a0cbb">
      <active>true</active>
      <description>EFIS-L ARPT</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_AIRPORTS)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="ARPT Left" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="d2923642-ae7e-49f9-aa22-9beab2186887">
      <active>true</active>
      <description>EFIS-R ARPT</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_SHOW_AIRPORTS2)" UUID="873b7ace-6238-416c-aff1-7047d028566e" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if(#=1,1,$)" />
        </modifiers>
        <display type="Output" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="ARPT Right" pinBrightness="255" />
        <preconditions />
        <configrefs>
          <configref active="True" ref="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c" placeholder="#" testvalue="1" />
        </configrefs>
      </settings>
    </config>
    <config guid="3e55ab33-31f6-4488-9808-65e2eab5965b">
      <active>true</active>
      <description>FCU INTEGRAL</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_POTENTIOMETER_16)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="$/4" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="Backlight Percentage" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="267c751c-958a-478b-9635-6cd05981c108">
      <active>true</active>
      <description>FCU BACKLIGHT</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_POTENTIOMETER_17)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="$*3.5" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="LCD Percentage" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="daa61ba8-20c4-4fef-a4f1-95a65a5880ac">
      <active>true</active>
      <description>Alt Mode</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_ALTITUDE_STATE)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="-" trigger="normal" address="LCD Percentage" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="02b3ec45-4c44-4919-a81e-8c1302436384">
      <active>true</active>
      <description>EFIS-L hPa</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:XMLVAR_BARO_SELECTOR_HPA_1)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="-" trigger="normal" address="LCD Percentage" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="a9c16c1a-5b2c-42c8-9ac4-5be134e33984">
      <active>true</active>
      <description>EFIS-R hPa</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:XMLVAR_BARO_SELECTOR_HPA_2)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="LcdDisplay" serial="-" trigger="normal" address="LCD Percentage" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="2749fdd2-ff44-4f0b-9022-3b75133c6a5b">
      <active>true</active>
      <description>QNH-L Forced Mode</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="" UUID="-" />
        <test type="Float" value="0" />
        <modifiers>
          <transformation active="True" expression="0" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="QFE Mode On/Off Left" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="483af313-ea82-4dfe-93d2-4a35f0e5d3ce">
      <active>true</active>
      <description>QNH-R Forced Mode</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="" UUID="-" />
        <test type="Float" value="0" />
        <modifiers>
          <transformation active="True" expression="0" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="QFE Mode On/Off Right" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="5da0c4bd-ba77-4005-9fe0-6393bc7ea52c">
      <active>true</active>
      <description>Test Mode</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_ANNLT_SWITCH)" UUID="0" />
        <test type="Float" value="1" />
        <modifiers>
          <transformation active="True" expression="if($=0, 1, 0)" />
        </modifiers>
        <display type="LcdDisplay" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" address="LCD Test On/Off" />
        <preconditions>
          <precondition type="config" active="true" ref="5a9068fd-cdda-4265-8d23-9b5ba2bbdf39" operand="=" value="1" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="5a9068fd-cdda-4265-8d23-9b5ba2bbdf39">
      <active>true</active>
      <description>Has Power</description>
      <settings msdata:InstanceType="MobiFlight.OutputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <source type="SimConnect" VarType="CODE" Value="(L:INI_AC_BUS1_DC_BUS1_POWERED)" UUID="-" />
        <test type="Float" value="1" />
        <modifiers />
        <display type="-" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" trigger="normal" pin="" pinBrightness="255" />
        <preconditions />
        <configrefs />
      </settings>
    </config>
  </outputs>
</MobiflightConnector>
```

# Inputs

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<MobiflightConnector>
  <inputs>
    <config guid="e73c546c-c953-45ca-a9b0-2dd6a7279453">
      <active>true</active>
      <description>Heading Inc</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 15" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_HEADING_DIAL_UP_COMMAND)" presetId="47491797-0de3-4ece-8de1-748426ea79f6" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="a529110a-2c37-4457-9e39-d9e16b1492d0">
      <active>true</active>
      <description>Heading Dec</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 14" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_HEADING_DIAL_DN_COMMAND)" presetId="47491797-0de3-4ece-8de1-748426ea79f6" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="bff85082-af7e-43fa-b47e-07d39b7ae989">
      <active>true</active>
      <description>Heading Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 16" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_MANAGED_HEADING_BUTTON)" presetId="d58856ac-a3dc-496b-86b7-9bcd2d13fb51" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="e941eaea-4f20-45f7-a0d5-f6d714fba31e">
      <active>true</active>
      <description>Heading Pull</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 17" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_SELECTED_HEADING_BUTTON)" presetId="ad648508-fe42-4d96-9eca-adccc6f0f0fc" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="36bb4059-9882-45f1-9761-bf24f3a53ef4">
      <active>true</active>
      <description>Altitude Inc</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 19" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_ALTITUDE_DIAL_UP_COMMAND)" presetId="9727a422-a970-47d9-8511-8511215b026e" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="11d7e106-1a05-4b93-a7a2-a06175e2ad5e">
      <active>true</active>
      <description>Altitude Dec</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 18" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_ALTITUDE_DIAL_DN_COMMAND)" presetId="9727a422-a970-47d9-8511-8511215b026e" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="88ecfe00-0d7b-499c-b6bd-64250782db2b">
      <active>true</active>
      <description>Altitude Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 20" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_ALTITUDE_PUSH_COMMAND)" presetId="ed9266d6-04e7-444f-abff-77ebb9610c88" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="d2041147-0f28-4942-b092-92d40b1862fe">
      <active>true</active>
      <description>Altitude Pull</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 21" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_ALTITUDE_PULL_COMMAND)" presetId="ed9266d6-04e7-444f-abff-77ebb9610c88" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="e3139e14-f1f5-4d07-a8d1-fb9d368f2ecf">
      <active>true</active>
      <description>Altitude 100</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 26" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_ALTITUDE_MODE_COMMAND)" presetId="0" />
        </button>
        <preconditions>
          <precondition type="config" active="true" ref="daa61ba8-20c4-4fef-a4f1-95a65a5880ac" operand="=" value="1" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="8bdadb75-efc5-44f3-8d2d-164ec9b8aef8">
      <active>true</active>
      <description>Altitude 1000</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 27" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_ALTITUDE_MODE_COMMAND)" presetId="5b62317c-8a7f-4ca0-8d04-5a1fbf700171" />
        </button>
        <preconditions>
          <precondition type="config" active="true" ref="daa61ba8-20c4-4fef-a4f1-95a65a5880ac" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="9c38e1a3-3db3-4de7-9e56-d70617eb9179">
      <active>true</active>
      <description>VS Up</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 23" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_VVI_DIAL_UP_COMMAND)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="2020bc5e-1a4c-402e-83bc-0b8c5f4f9d6f">
      <active>true</active>
      <description>VS Down</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 22" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_VVI_DIAL_DN_COMMAND)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="57fa1178-e19d-421f-837d-f40d47cd30ad">
      <active>true</active>
      <description>VS Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 24" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_PUSH_COMMAND)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="c1f768a3-b104-4abb-a96e-fb688057d8f5">
      <active>true</active>
      <description>VS Pull</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 25" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:AP9_BUTTON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="a643a9a3-e5d8-4811-9c93-c339c63101ef">
      <active>true</active>
      <description>Speed Inc</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 11" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_AIRSPEED_DIAL_UP_COMMAND)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="04cf5855-5c4e-43de-9599-50a677a89fc0">
      <active>true</active>
      <description>Speed Dec</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 10" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_AIRSPEED_DIAL_DN_COMMAND)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="5808646a-266c-46a5-8767-63a22b7233c0">
      <active>true</active>
      <description>Speed Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 12" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_MANAGED_SPEED_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="7904a2bf-9257-44e4-92e5-6358d6ae9ff3">
      <active>true</active>
      <description>Speed Pull</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 13" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_SELECTED_SPEED_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="8f049330-1039-4cc4-8f32-4786f65732b3">
      <active>true</active>
      <description>SPD MACH</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 1" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_SPD_MACH_BUTTON)" presetId="0" />
          <onRelease type="MSFS2020CustomInputAction" command="" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="faf30b20-6b54-48bb-ac43-649af2cc6608">
      <active>true</active>
      <description>HDG TRK</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 3" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_HDG_VS_COMMAND)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="8f1eba84-5005-4ad1-80c8-5a4ec2c85d84">
      <active>true</active>
      <description>Metric Alt</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 8" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command=" (L:INI_FCU_METRIC_STATE) ! (&gt;L:INI_FCU_METRIC_STATE)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="0fc84e75-a004-4b85-82f5-63cc3460c806">
      <active>true</active>
      <description>AP1 Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 4" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_AP1_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="d56a826c-fe25-4ed6-b98d-afa81c9b0e1e">
      <active>true</active>
      <description>AP2 Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 5" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_AP2_BUTTON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="f1212abf-d995-4b7e-80f7-a1f688cb58c7">
      <active>true</active>
      <description>ATHR Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 6" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:AP8_BUTTON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="329f775d-94e7-427f-b222-211693e4a5f7">
      <active>true</active>
      <description>LOC MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 2" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:AP6_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="6e885f9d-639c-4316-86c9-0e9d27cc8096">
      <active>true</active>
      <description>ALT MODE (A33X)</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 7" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_FCU_LEVEL_OFF_COMMAND)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="ea59b05e-7383-4797-8b21-dd6cb991e0b6">
      <active>true</active>
      <description>EXPED MODE (A32X)</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 7" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:A320_FCU_EXPEDITE_COMMAND)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="bddc7148-3a73-42a6-a084-a5d353e63b05">
      <active>true</active>
      <description>APPR MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 9" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:AP7_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="d7ca83a8-0561-40c6-a62c-ae4404f5378f">
      <active>true</active>
      <description>EFIS-L FD</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 33" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="(L:INI_FD1_ON, Bool) ! (&gt;L:INI_FD1_ON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="d8b9690f-7435-435e-adbd-66db7ab5bea1">
      <active>true</active>
      <description>EFIS-R FD</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 65" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="(L:INI_FD2_ON, Bool) ! (&gt;L:INI_FD2_ON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="c640851c-a8d0-4057-8725-6d24b620c8e1">
      <active>true</active>
      <description>EFIS-L LS</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 34" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="(L:INI_LS_CAPTAIN, Bool) ! (&gt;L:INI_LS_CAPTAIN)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="4cd8d7e7-38d3-473c-9e13-16ccebb51801">
      <active>true</active>
      <description>EFIS-R LS</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 66" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="(L:INI_LS_FO, Bool) ! (&gt;L:INI_LS_FO)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="b42bf364-d16c-481a-8900-91bc5323af08">
      <active>true</active>
      <description>EFIS-L BARO UP</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 43" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;K:KOHLSMAN_INC) 0 (&gt;L:XMLVAR_Baro1_Mode)&#xA;(L:A310_INSTRUMENTS_LINKED, Bool) if{&#xA;   (A:KOHLSMAN SETTING MB:1, millibar) 16 * (&gt;K:2:KOHLSMAN_SET)&#xA;   (A:KOHLSMAN SETTING MB:1, millibar) 16 * (&gt;K:3:KOHLSMAN_SET)&#xA;   0 (&gt;L:XMLVAR_Baro2_Mode) 0 (&gt;L:XMLVAR_Baro3_Mode) }" presetId="d1ae719d-93db-422e-bc4d-20f09dbad816" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="9be71726-3750-4b33-a494-ab537e5c5e1d">
      <active>true</active>
      <description>EFIS-R BARO UP</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 75" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;K:KOHLSMAN_INC) 0 (&gt;L:XMLVAR_Baro2_Mode) &#xA;(L:A310_INSTRUMENTS_LINKED, Bool) if{&#xA;   (A:KOHLSMAN SETTING MB:2, millibar) 16 * (&gt;K:1:KOHLSMAN_SET)&#xA;   (A:KOHLSMAN SETTING MB:2, millibar) 16 * (&gt;K:3:KOHLSMAN_SET)&#xA;   0 (&gt;L:XMLVAR_Baro1_Mode)  0 (&gt;L:XMLVAR_Baro3_Mode) }" presetId="4a71a4e4-40fb-4fb8-8b2c-1c2a70826a03" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="f68a613f-b102-44a9-a4cc-590060339f01">
      <active>true</active>
      <description>EFIS-L BARO DOWN</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 42" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;K:KOHLSMAN_DEC) 0 (&gt;L:XMLVAR_Baro1_Mode)&#xA;(L:A310_INSTRUMENTS_LINKED, Bool) if{&#xA;   (A:KOHLSMAN SETTING MB:1, millibar) 16 * (&gt;K:2:KOHLSMAN_SET)&#xA;   (A:KOHLSMAN SETTING MB:1, millibar) 16 * (&gt;K:3:KOHLSMAN_SET) &#xA;   0 (&gt;L:XMLVAR_Baro2_Mode) 0 (&gt;L:XMLVAR_Baro3_Mode) }" presetId="386fcb4d-c309-4506-9459-a4247646b655" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="f4ce39e8-603d-4273-b3ba-2247f4a5ec59">
      <active>true</active>
      <description>EFIS-R BARO DOWN</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 74" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;K:KOHLSMAN_DEC) 0 (&gt;L:XMLVAR_Baro2_Mode) &#xA;(L:A310_INSTRUMENTS_LINKED, Bool) if{&#xA;   (A:KOHLSMAN SETTING MB:2, millibar) 16 * (&gt;K:1:KOHLSMAN_SET)&#xA;   (A:KOHLSMAN SETTING MB:2, millibar) 16 * (&gt;K:3:KOHLSMAN_SET)&#xA;   0 (&gt;L:XMLVAR_Baro1_Mode)  0 (&gt;L:XMLVAR_Baro3_Mode) }" presetId="dde1f54e-8772-476d-9a78-2633835443ad" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="670605de-80dd-49e8-bbaa-1c50e0ea3096">
      <active>true</active>
      <description>EFIS-L BARO PUSH</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 40" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_1_ALTIMETER_PUSH_COMMAND)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="9094b71e-8d4d-4078-9129-05ccd4b3f717">
      <active>true</active>
      <description>EFIS-R BARO PUSH</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 72" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_2_ALTIMETER_PUSH_COMMAND)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="34942678-82db-428f-84ea-c9b0ca8b6adf">
      <active>true</active>
      <description>EFIS-L BARO PULL</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 41" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_1_ALTIMETER_PULL_COMMAND)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="ace75d7c-aed4-40cf-9526-09bb67ba8859">
      <active>true</active>
      <description>EFIS-R BARO PULL</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 73" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_2_ALTIMETER_PULL_COMMAND)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="3112255b-8cbe-4c66-9211-6f2a799aed20">
      <active>true</active>
      <description>EFIS-L BARO inHg</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 44" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:XMLVAR_Baro_Selector_HPA_1)" presetId="f75171e3-eb64-41b5-8982-892ee2c548de" />
        </button>
        <preconditions>
          <precondition type="config" active="true" ref="02b3ec45-4c44-4919-a81e-8c1302436384" operand="=" value="1" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="5baec745-aed4-4430-a89e-cf829ffde3af">
      <active>true</active>
      <description>EFIS-R BARO inHg</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 76" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:XMLVAR_Baro_Selector_HPA_2)" presetId="f75171e3-eb64-41b5-8982-892ee2c548de" />
        </button>
        <preconditions>
          <precondition type="config" active="true" ref="a9c16c1a-5b2c-42c8-9ac4-5be134e33984" operand="=" value="1" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="b6fc1c2a-505c-4f82-96f2-efd6b77b64b2">
      <active>true</active>
      <description>EFIS-L BARO hPa</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 45" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:XMLVAR_Baro_Selector_HPA_1)" presetId="f75171e3-eb64-41b5-8982-892ee2c548de" />
        </button>
        <preconditions>
          <precondition type="config" active="true" ref="02b3ec45-4c44-4919-a81e-8c1302436384" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="e03ab5a6-96b2-4761-ae55-cd370c8e472f">
      <active>true</active>
      <description>EFIS-R BARO hPa</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 77" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:XMLVAR_Baro_Selector_HPA_2)" presetId="f75171e3-eb64-41b5-8982-892ee2c548de" />
        </button>
        <preconditions>
          <precondition type="config" active="true" ref="a9c16c1a-5b2c-42c8-9ac4-5be134e33984" operand="=" value="0" logic="and" />
        </preconditions>
        <configrefs />
      </settings>
    </config>
    <config guid="adc347a1-3d26-47a7-a9e7-c168df230bb2">
      <active>true</active>
      <description>EFIS-L CSTR Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 35" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_CPT_CSTR_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="0e1df824-d56b-4373-9cba-ada2aecb4c44">
      <active>true</active>
      <description>EFIS-R CSTR Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 67" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_FO_CSTR_BUTTON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="99c6f5b8-9c26-4451-a6e1-26ce8b848b27">
      <active>true</active>
      <description>EFIS-L WPT Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 36" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_CPT_FIXES_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="9e4afc7b-90ac-4c57-8a40-93d44f8b101f">
      <active>true</active>
      <description>EFIS-R WPT Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 68" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_FO_FIXES_BUTTON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="463916ee-c8d6-4c24-a593-1b693148e116">
      <active>true</active>
      <description>EFIS-L VOR.D Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 37" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_CPT_VOR_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="6059d2ed-5538-4564-aa5a-502dc09c492e">
      <active>true</active>
      <description>EFIS-R VOR.D Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 69" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_FO_VOR_BUTTON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="da1e4c2f-e6c8-4d0b-bc25-6901b15bac5e">
      <active>true</active>
      <description>EFIS-L NDB Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 38" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_CPT_NDB_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="86d21be8-ed2d-488a-8411-e59884f32694">
      <active>true</active>
      <description>EFIS-R NDB Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 70" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_FO_NDB_BUTTON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="44d114a2-ca50-411e-ac78-27e0413676d3">
      <active>true</active>
      <description>EFIS-L ARPT Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 39" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_CPT_ARPT_BUTTON)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="025919b8-da82-4804-99c6-178cf9f64ab2">
      <active>true</active>
      <description>EFIS-R ARPT Push</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 71" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_EFIS_FO_ARPT_BUTTON)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="de3b0e59-80b6-4a7a-8804-a7f35d3e4adc">
      <active>true</active>
      <description>EFIS-L ND LS MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 46" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:INI_MAP_MODE_CAPT_SWITCH)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="cf1e3e64-b8b2-4f34-b733-a7dcfccc2dee">
      <active>true</active>
      <description>EFIS-R ND LS MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 78" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:INI_MAP_MODE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="67636134-3446-42a6-98f4-cd71c779d028">
      <active>true</active>
      <description>EFIS-L ND VOR MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 47" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_MAP_MODE_CAPT_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="4b2060cf-6d18-4ae9-bdd0-571d5d33d5c9">
      <active>true</active>
      <description>EFIS-R ND VOR MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 79" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_MAP_MODE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="d832c791-ce9b-4713-bbdc-0d40ee238c56">
      <active>true</active>
      <description>EFIS-L ND NAV MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 48" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;L:INI_MAP_MODE_CAPT_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="c540003a-9706-4f70-800d-3d7fda16a414">
      <active>true</active>
      <description>EFIS-R ND NAV MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 80" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;L:INI_MAP_MODE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="2e1490dd-6dac-40c6-86b7-31a607a12a10">
      <active>true</active>
      <description>EFIS-L ND ARC MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 49" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="3 (&gt;L:INI_MAP_MODE_CAPT_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="327e60d8-13c6-4bd2-bc17-da45314b0ecf">
      <active>true</active>
      <description>EFIS-R ND ARC MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 81" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="3 (&gt;L:INI_MAP_MODE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="f0062b64-a98e-43c7-a620-a01a2ce9acfe">
      <active>true</active>
      <description>EFIS-L ND PLAN MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 50" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="4 (&gt;L:INI_MAP_MODE_CAPT_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="02ab371b-f0c2-46df-94a3-5696da1f8b05">
      <active>true</active>
      <description>EFIS-R ND PLAN MODE</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 82" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="4 (&gt;L:INI_MAP_MODE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="fe6ae722-cff1-48b0-a3bd-4b3f4cf9bc18">
      <active>true</active>
      <description>EFIS-L ND 10</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 51" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:INI_MAP_RANGE_CAPT_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="984d2e90-7824-4605-858c-dc0e6a0f2948">
      <active>true</active>
      <description>EFIS-R ND 10</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 83" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:INI_MAP_RANGE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="8b915d83-5d99-4425-acda-0405cf199904">
      <active>true</active>
      <description>EFIS-L ND 20</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 52" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_MAP_RANGE_CAPT_SWITCH)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="2c0d4445-0700-445c-879a-714039cea3e3">
      <active>true</active>
      <description>EFIS-R ND 20</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 84" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_MAP_RANGE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="81dcb494-2f9e-4d58-9314-b11a867bef5c">
      <active>true</active>
      <description>EFIS-L ND 40</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 53" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;L:INI_MAP_RANGE_CAPT_SWITCH)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="a327ce4e-3490-4373-8090-048b016097c0">
      <active>true</active>
      <description>EFIS-R ND 40</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 85" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;L:INI_MAP_RANGE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="ff7b5a52-7bbf-4420-bbce-a6b14985cb03">
      <active>true</active>
      <description>EFIS-L ND 80</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 54" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="3 (&gt;L:INI_MAP_RANGE_CAPT_SWITCH)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="719bfcb1-6627-48fc-ad92-b2a4f1675eb9">
      <active>true</active>
      <description>EFIS-R ND 80</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 86" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="3 (&gt;L:INI_MAP_RANGE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="1860100d-5d31-4c1f-80f4-889096fbdf5b">
      <active>true</active>
      <description>EFIS-L ND 160</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 55" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="4 (&gt;L:INI_MAP_RANGE_CAPT_SWITCH)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="cb5d6ac1-7fe8-4886-be3c-80515cccec0f">
      <active>true</active>
      <description>EFIS-R ND 160</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 87" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="4 (&gt;L:INI_MAP_RANGE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="0a53abb6-8ead-40b0-8301-3b9c1a7aacfe">
      <active>true</active>
      <description>EFIS-L ND 320</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 56" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="5 (&gt;L:INI_MAP_RANGE_CAPT_SWITCH)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="af2d7702-fd8f-4bc6-a7a3-b26cec237e17">
      <active>true</active>
      <description>EFIS-R ND 320</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 88" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="5 (&gt;L:INI_MAP_RANGE_FO_SWITCH)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="2d4a6c97-a535-43a7-b377-6b4ee94c80ac">
      <active>true</active>
      <description>EFIS-L NAV 1 ADF</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 57" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:INI_VOR_ADF1_CAPT_STATE)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="b25532d8-5927-4ed1-a5b6-b24c9b2dcc25">
      <active>true</active>
      <description>EFIS-R NAV 1 ADF</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 91" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:INI_VOR_ADF1_FO_STATE)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="6d80daf4-f5df-4469-83f2-3aa1453f2c54">
      <active>true</active>
      <description>EFIS-L NAV 1 OFF</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 58" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_VOR_ADF1_CAPT_STATE)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="8d348875-1a3c-43bd-a8b2-7b3721c6bbc5">
      <active>true</active>
      <description>EFIS-R NAV 1 OFF</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 90" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_VOR_ADF1_FO_STATE)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="9a2a4cc5-89ed-4ee0-91eb-1f8d48bd4b23">
      <active>true</active>
      <description>EFIS-L NAV 1 VOR</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 59" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;L:INI_VOR_ADF1_CAPT_STATE)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="3ea359f1-07fd-44c6-a7ff-b2a62346b1cb">
      <active>true</active>
      <description>EFIS-R NAV 1 VOR</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 89" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;L:INI_VOR_ADF1_FO_STATE)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="225a2899-4728-455c-a6fa-54e62a7e2988">
      <active>true</active>
      <description>EFIS-L NAV 2 ADF</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 60" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:INI_VOR_ADF2_CAPT_STATE)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="80f749cf-739b-45e1-a7cf-d8a6c68ede36">
      <active>true</active>
      <description>EFIS-R NAV 2 ADF</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 94" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="0 (&gt;L:INI_VOR_ADF2_FO_STATE)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="6da6599e-184b-4543-b66b-a7801aa12c6d">
      <active>true</active>
      <description>EFIS-L NAV 2 OFF</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 61" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_VOR_ADF2_CAPT_STATE)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="8935f89c-6c18-4c2d-9f93-fc40002795bc">
      <active>true</active>
      <description>EFIS-R NAV 2 OFF</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 93" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="1 (&gt;L:INI_VOR_ADF2_FO_STATE)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="9d7a0c5b-d3e2-4c6c-b563-ed7190fe9c28">
      <active>true</active>
      <description>EFIS-L NAV 2 VOR</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 62" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;L:INI_VOR_ADF2_CAPT_STATE)" presetId="-" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
    <config guid="b48a6b4e-4e67-4a7a-95da-fee9a99dbb83">
      <active>true</active>
      <description>EFIS-R NAV 2 VOR</description>
      <settings msdata:InstanceType="MobiFlight.InputConfigItem, MFConnector, Version=0.0.1825.1045, Culture=neutral, PublicKeyToken=null" serial="WINWING FCU-320 + EFIS-32L + EFIS-32R / JS-7c9f1380-913c-11ef-8001-444553540000" name="Button 92" type="Button" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
        <button>
          <onPress type="MSFS2020CustomInputAction" command="2 (&gt;L:INI_VOR_ADF2_FO_STATE)" presetId="0" />
        </button>
        <preconditions />
        <configrefs />
      </settings>
    </config>
  </inputs>
</MobiflightConnector>
```