 
                                                                                local v0="1.5.0";      
                                                                        local v1=                                        
                                                                                                                                   
                                                                                                                                         
                                                                                                                                           
                                                                                                                                             
                                                                                                                                               
                                                                                                                                                 
                                                                                                                                                   
                                                                                                                                                     
                                                                                                                                                       
                                                "https://raw.githubusercontent.com/eduardosantana66g-dotcom/NEXORA-HUB/refs/heads/main/version.json";    
                                                local v2=                                                                                                  
                                                                                                                                                             
                                                                                                                                                             
                                                                                                                                                               
                                                                                                                                                                 
                                                                                                                                                                   
                                                                                                                                                                     
                                          "https://discord.com/api/webhooks/1581816133542084651/ZjOIAzZ8WT8EGx1nT18a0-6mnPkLtLEF9bdnqCSyo4ovag-sdPs4a2V759UPjLI9GI-r"  
                                          ;local v3="https://raw.githubusercontent.com/SiriusSoftwareLtd/Rayfield/main/source.lua";local v4,v5="VELTRON_LICENSE.txt",  
                                        "VELTRON_CONFIG.txt";local v6="https://discord.gg/RVJGCtSS9x";local v7="VELTRON FPS v1.5 | by Eduardo Santana";local v8=         
                                        "Premium Optimizer v1.5";local v9={"VELTRON-PERM-7K2Q9X",             --[[==============================]]"VELTRON-PERM-M4T8ZB",   
                                        "VELTRON-PERM-R9W3LC","VELTRON-PERM-H6P1VN",                --[[============================================]]                     
                                        "VELTRON-PERM-D8J5QF","VELTRON-PERM-X3N7GT",            --[[======================================================]]                 
                                      "VELTRON-PERM-B5Y2KM","VELTRON-PERM-Z1C6RW",          --[[==========================================================]]                   
                                      "VELTRON-PERM-F4L9HD","VELTRON-PERM-Q7V3PS"};local  --[[==============================================================]]v10={            
                                      "VELTRON-TEMP-A8D3KQ","VELTRON-TEMP-N5X7WE",        --[[================================================================]]                 
                                      "VELTRON-TEMP-G2R9TY","VELTRON-TEMP-J6M4PL",        --[[==================================================================]]               
                                      "VELTRON-TEMP-C9B1ZV","VELTRON-TEMP-U3H8FN",        --[[==================================================================]]                   
                                    "VELTRON-TEMP-E7Q5XC","VELTRON-TEMP-W1K6MJ",          --[[====================================================================]]               
                    "VELTRON-TEMP-S4Z2DR","VELTRON-TEMP-P8T9GB"};local function v11(v51)  --[[====================================================================]]print(           
              "[VELTRON] "   .. tostring(v51) );end local function v12(v52,v53,...) local --[[======================================================================]] v54=1486 -(   
            998 + 488) ;local v55;local v56;while true do if (v54==(1 + 0)) then return   --[[======================================================================]]v55;end if (   
          v54==(0 + 0)) then v55,v56=pcall(v53,...);if  not v55 then warn(                --[[======================================================================]]               
        "[VELTRON] Erro em "   .. tostring(v52)   .. ": "   .. tostring(v56) );end v54=   --[[======================================================================]]773 -(201 +    
        571) ;end end end local v13={};pcall(function() local v57=1138 -(116 + 1022) ;    --[[======================================================================]]while true do  
       if (v57==2) then v13.request,v13.http_request=request,http_request;v13.synrequest= --[[======================================================================]]syn and syn.   
      request ;v57=3;end if (v57==(4 -3)) then v13.setclipboard,v13.toclipboard,v13.openurl --[[==================================================================]],v13.OpenUrl=    
      setclipboard,toclipboard,openurl,OpenUrl;v13.getfpscap,v13.setfpscap,v13.gethwid,v13. --[[================================================================]]gethui=getfpscap,  
    setfpscap,gethwid,gethui;v57=2;end if (v57==(2 + 1)) then v13.httprequest=http and http --[[==============================================================]].request ;break;   
    end if (v57==(0 -0)) then v13.loadstring=loadstring;v13.isfile,v13.readfile,v13.writefile --[[==========================================================]],v13.delfile=isfile  
    ,readfile,writefile,delfile;v57=3 -2 ;end end end);local v14=_G;local v15,v16,v17,v18,v19,  --[[====================================================]]v20,v21,v22;local        
    function v23(v58) local v59,v60=pcall(function() return game:HttpGet(v58);end);if (v59 and (  --[[==============================================]]type(v60)=="string") and   
    ( #v60>(859 -(814 + 45)))) then return v60;end local v61=v13.request or v13.http_request or v13.  --[[====================================]]synrequest or v13.httprequest  
     ;if v61 then local v107=0 -0 ;local v108;local v109;while true do if (v107==(0 + 0)) then v108,v109= --[[========================]]pcall(v61,{Url=v58,Method="GET"});if   
    (v108 and (type(v109)=="table") and (type(v109.Body)=="string") and ( #v109.Body>0)) then return v109.Body;end break;end end end return nil,tostring(v60);end local      
  function v24(v62) local v63=0;local v64;local v65;local v66;local v67;local v68;local v69;while true do if (v63==(2 + 2)) then return v69;end if (v63==(886 -(261 + 624  
  ))) then if (type(v13.loadstring)~="function") then warn("[VELTRON] Este executor não tem loadstring.");return nil;end v66,v67=v13.loadstring(v64);v63=3 -1 ;end if (  
  v63==2) then if (type(v66)~="function") then warn("[VELTRON] Compilação da Rayfield falhou: "   .. tostring(v67) );return nil;end v68,v69=pcall(v66);v63=3;end if (v63   
  ==3) then if  not v68 then local v189=1080 -(1020 + 60) ;while true do if (v189==(1423 -(630 + 793))) then warn("[VELTRON] Execução da Rayfield falhou: "   .. tostring  
  (v69) );return nil;end end end if ((type(v69)~="table") or (type(v69.CreateWindow)~="function")) then warn("[VELTRON] A Rayfield retornou um valor inválido.");return    
  nil;end v63=4;end if (v63==(0 -0)) then v64,v65=v23(v62);if  not v64 then warn("[VELTRON] Download falhou: "   .. tostring(v65) );return nil;end v63=4 -3 ;end end end   
  v18=v24(v3);if  not v18 then local v102=0 + 0 ;while true do if ((0 -0)==v102) then warn("[VELTRON] ERRO FATAL: a Rayfield não carregou. O script foi encerrado.");      
  return;end end end v11("Rayfield OK");if v14.VeltronFechar then pcall(v14.VeltronFechar);end v14.VeltronRunning=true;v14.VeltronFechar=function() local v70=0;while      
  true do if (v70==0) then v14.VeltronRunning,v14.VeltronFechar=nil,nil;pcall(function() if v15 then v15:Destroy();end end);v70=1748 -(760 + 987) ;end if (v70==1) then    
  pcall(function() v18:Destroy();end);break;end end end;local function v27(v71) return game:GetService(v71);end local v28,v29,v30,v31,v32=v27("Players"),v27("Lighting"),  
  v27("RunService"),v27("Workspace"),v27("HttpService");local v33,v34,v35,v36=v27("SoundService"),v27("StarterGui"),v27("Stats"),v27("UserInputService");local v37=v28.    
  LocalPlayer;local v38=Enum.CoreGuiType;local function v39(v72) local v73=Instance.new("ScreenGui");v73.Name,v73.ResetOnSpawn,v73.ZIndexBehavior=v72,false,Enum.            
  ZIndexBehavior.Sibling;if  not pcall(function() v73.Parent=(v13.gethui and v13.gethui()) or v27("CoreGui") ;end) then v73.Parent=v37:WaitForChild("PlayerGui");end return  
   v73;end local function v40(v78,v79,v80) pcall(function() v18:Notify({Title=v78,Content=v79,Duration=v80 or (1916 -(1789 + 124)) });end);end local v41;pcall(function()    
  v41=v27("RbxAnalyticsService"):GetClientId();end);if ( not v41 and (type(v13.gethwid)=="function")) then pcall(function() v41=v13.gethwid();end);end v41=v41 or (tostring  
  (v37.UserId)   .. "_"   .. os.time()) ;local v42,v43=pcall(function() return (tostring(v41):gsub("[|%s]",""));end);v41=(v42 and v43) or tostring(v41) ;local function v44  
  (v81) local v82=v32:JSONEncode({content="Key ["   .. v81   .. "] ativada no HWID ["   .. v41   .. "]" });local v83=v13.request or v13.http_request or v13.synrequest or    
  v13.httprequest ;pcall(function() if v83 then local v135=v83({Url=v2,Method="POST",Headers={["Content-Type"]="application/json"},Body=v82});assert(v135 and v135.          
  StatusCode and (v135.StatusCode>=(966 -(745 + 21))) and (v135.StatusCode<300) );else v32:PostAsync(v2,v82);end end);end local v45={};pcall(function() if (v13.isfile and   
  v13.isfile(v4)) then local v111=0 + 0 ;local v112;local v113;local v114;while true do if (v111==(0 -0)) then v112,v113,v114=v13.readfile(v4):match(                        
  "^([^|]+)|([^|]+)|?(%d*)");if (v112==v41) then v45={key=v113,fim=tonumber(v114) or (0 -0) };else pcall(v13.delfile,v4);end break;end end end end);local function v46(v84)  
   v84=tostring(v84 or "" ):gsub("%s",""):upper();local v85=table.find(v10,v84);if ( not v85 and  not table.find(v9,v84)) then return nil,"Key Inválida";end local v86=0 +   
  0 ;if v85 then local v115=0 + 0 ;while true do if (v115==(1055 -(87 + 968))) then v86=((v45.key==v84) and v45.fim) or (os.time() + ((132 -102) * (78388 + 8012))) ;if (os  
  .time()>=v86) then return nil,"Key expirada";end break;end end end return v86;end local function v47() local v87=0 -0 ;local v88;local v89;local v90;local v91;local v92;  
  local v93;local v94;while true do if (v87==3) then v90("TextButton","Verificar",1528 -(447 + 966) ).Activated:Connect(function() if v93 then return;end local v168=v92.  
  Text:gsub("%s",""):upper();local v169,v170=v46(v168);if (v169~=nil) then local v190=0 -0 ;while true do if (v190==0) then pcall(function() if v13.writefile then v13.    
  writefile(v4,v41   .. "|"   .. v168   .. "|"   .. v169 );end end);task.spawn(v44,v168);v190=1818 -(1703 + 114) ;end if (v190==(702 -(376 + 325))) then v93=v169;break;   
    end end else v91.Text,v91.TextColor3=v170 or "Key Inválida" ,Color3.fromRGB(417 -162 ,80,246 -166 );end end);v94=os.clock();while  not v93 and v88.Parent and ((os.    
    clock() -v94)<300)  do task.wait(0.1);end v88:Destroy();v87=2 + 2 ;end if (v87==2) then v91.BackgroundTransparency,v91.TextSize=1,34 -18 ;v92=v90("TextBox","",72 -(9  
     + 5) );v92.PlaceholderText,v92.ClearTextOnFocus="VELTRON-...",false;v93=nil;v87=3;end if (v87==(380 -(85 + 291))) then return v93;end if (v87==1) then Instance.new(  
    "UICorner",v89).CornerRadius=UDim.new(0,1275 -(243 + 1022) );v90=nil;function v90(v171,v172,v173) local v174=Instance.new(v171);v174.Size,v174.Position,v174.          
      BackgroundColor3=UDim2.new(3 -2 , -(25 + 5),1180 -(1123 + 57) ,40),UDim2.fromOffset(13 + 2 ,v173),Color3.fromRGB(299 -(163 + 91) ,1975 -(1869 + 61) ,14 + 36 );    
      v174.TextColor3,v174.Font,v174.TextSize,v174.Text,v174.Parent=Color3.new(3 -2 ,1 -0 ,1 + 0 ),Enum.Font.GothamMedium,20 -5 ,v172,v89;Instance.new("UICorner",v174)  
      .CornerRadius=UDim.new(0,6);return v174;end v91=v90("TextLabel","VELTRON FPS - Digite a Key",12 + 0 );v87=1476 -(1329 + 145) ;end if (v87==(971 -(140 + 831)))     
        then v88=v39("VeltronKey");v89=Instance.new("Frame");v89.Size,v89.AnchorPoint,v89.Position=UDim2.fromOffset(2170 -(1409 + 441) ,898 -(15 + 703) ),Vector2.new(   
        0.5,0.5),UDim2.fromScale(0.5,0.5);v89.BackgroundColor3,v89.Parent=Color3.fromRGB(25,12 + 13 ,466 -(262 + 176) ),v88;v87=1;end end end local v48;v12("Key",       
        function() local v95=1721 -(345 + 1376) ;while true do if (v95==(688 -(198 + 490))) then v48=v45.key and select(4 -3 ,v46(v45.key)) ;v48=v48 or v47() ;break;    
          end end end);if  not v48 then local v104=0 -0 ;while true do if (v104==(1206 -(696 + 510))) then warn("[VELTRON] Key não validada. Encerrando.");pcall(      
            function() v18:Destroy();end);v104=1 -0 ;end if (v104==1) then v14.VeltronRunning,v14.VeltronFechar=nil,nil;return;end end end v11("Key validada");local   
              function v49() local v96=0;local v97;local v98;while true do if (v96==(1262 -(1091 + 171))) then v97,v98=pcall(function() v19=v18:CreateWindow({Name=    
                "VELTRON FPS",LoadingTitle="VELTRON FPS",LoadingSubtitle=v8,Theme="Default",ConfigurationSaving={Enabled=false},KeySystem=false});end);if ( not v97    
                  or  not v19) then warn("[VELTRON] CreateWindow completo falhou: "   .. tostring(v98)   .. " | tentando janela mínima..." );v97,v98=pcall(function  
                      () v19=v18:CreateWindow({Name="VELTRON FPS",KeySystem=false});end);end v96=1 + 0 ;end if (v96==2) then v20=v19:CreateTab("Otimização","gauge"  
                                  );v21=v19:CreateTab("Configurações","settings");v96=9 -6 ;end if (v96==(9 -6)) then v22=v19:CreateTab("Info","info");v11(          
                                      "Tabs criadas");break;end if (v96==(375 -(123 + 251))) then if  not v19 then error("janela não pôde ser criada: "   ..         
                                      tostring(v98) );end v11("Janela criada");v96=9 -7 ;end end            end if ( not v12("criarJanelaETabs",v49) or  not v19 or  
                                        not v20) then warn(                                                                                                        
                                                                                                                                                                   
                                                                                                                                                                   
                                                                                                                                                                   
                                                                                                                                                                   
                                                                                                                                                                 
                                                                                                                                                                 
                                                                                                                                                                 
                                                                                                                                                               
                                                                                                                                                               
                                                                                                                                                             
                                                                                                                                                             
                                                                                                                                                           
                                                                                                                                                       
                                                                                                                                                   
                                                                                                                                           
                                                                                             
                                                                                           
                                                                                         
                                                                                   


"[VELTRON] ERRO FATAL: a interface não pôde ser criada. O script foi encerrado.");v14.VeltronRunning,v14.VeltronFechar=nil,nil;return;end v12("HUD",function() local v99=0;while true do if (v99==(698 -(208 + 490))) then v15=v39("VeltronFPS");v16=Instance.new("TextLabel");v16.Size,v16.AnchorPoint,v16.Position=UDim2.fromOffset(17 + 173 ,13 + 15 ),Vector2.new(0.5,0),UDim2.new(836.5 -(660 + 176) ,0 + 0 ,0,8);v99=203 -(14 + 188) ;end if (v99==(676 -(534 + 141))) then v16.BackgroundColor3,v16.BackgroundTransparency,v16.TextColor3=Color3.new(0,0,0 + 0 ),0.4 + 0 ,Color3.new(1 + 0 ,1 -0 ,1 -0 );v16.Font,v16.TextSize,v16.Text=Enum.Font.GothamBold,39 -25 ,"FPS: ... | RAM: ...";v16.Parent=v15;v99=2;end if (3==v99) then v17.BackgroundTransparency,v17.TextColor3=1,Color3.fromRGB(86 + 74 ,102 + 58 ,566 -(115 + 281) );v17.Font,v17.TextSize,v17.Text=Enum.Font.Gotham,11,v7;v17.Parent=v15;break;end if ((4 -2)==v99) then Instance.new("UICorner",v16).CornerRadius=UDim.new(0 + 0 ,14 -8 );v17=Instance.new("TextLabel");v17.Size,v17.AnchorPoint,v17.Position=UDim2.fromOffset(1026 -746 ,885 -(550 + 317) ),Vector2.new(0.5 -0 ,1),UDim2.new(0.5 -0 ,0 -0 ,1, -6);v99=288 -(134 + 151) ;end end end);v11("HUD criada");local function v50() local v100=1665 -(970 + 695) ;local v101;while true do if (1==v100) then if  not v101 then pcall(function() v101=math.floor((collectgarbage("count")/(1953 -929)) + (1990.5 -(582 + 1408)) );end);end return v101;end if (v100==(0 -0)) then v101=nil;pcall(function() local v187=v35:FindFirstChild("PerformanceStats");local v188=v187 and (v187:FindFirstChild("Memory") or v187:FindFirstChild("MemoryUsage")) ;if (v188 and (v188:IsA("NumberValue") or v188:IsA("IntValue"))) then v101=math.floor((v188.Value/(1319341 -270765)) + (0.5 -0) );end end);v100=1825 -(1195 + 629) ;end end end
