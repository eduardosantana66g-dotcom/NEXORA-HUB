 
                                                                                local v0=              
                                                                                                                         
                                                                                                                                   
                                                                                                                                         
                                                                                                                                           
                                                                                                                                             
                                                                                                                                               
                                                                                                                                                 
                                                                                                                                                   
                                                                                                                                                     
                                                                                                                                                       
                                                                                                                                                         
                                                                                                                                                           
                                                                                                                                                             
                                                                                                                                                             
                                                                                                                                                               
                                                                                                                                                                 
                                                                                                                                                                   
                                                                                                                                                                     
                                          "https://discord.com/api/webhooks/1581816133542084651/ZjOIAzZ8WT8EGx1nT18a0-6mnPkLtLEF9bdnqCSyo4ovag-sdPs4a2V759UPjLI9GI-r"  
                                          ;local v1="VELTRON_LICENSE.txt";local v2={"VELTRON-PERM-7K2Q9X","VELTRON-PERM-M4T8ZB","VELTRON-PERM-R9W3LC",                 
                                        "VELTRON-PERM-H6P1VN","VELTRON-PERM-D8J5QF","VELTRON-PERM-X3N7GT","VELTRON-PERM-B5Y2KM","VELTRON-PERM-Z1C6RW",                   
                                        "VELTRON-PERM-F4L9HD","VELTRON-PERM-Q7V3PS"};local v3={               --[[==============================]]"VELTRON-TEMP-A8D3KQ",   
                                        "VELTRON-TEMP-N5X7WE","VELTRON-TEMP-G2R9TY",                --[[============================================]]                     
                                        "VELTRON-TEMP-J6M4PL","VELTRON-TEMP-C9B1ZV",            --[[======================================================]]                 
                                      "VELTRON-TEMP-U3H8FN","VELTRON-TEMP-E7Q5XC",          --[[==========================================================]]                   
                                      "VELTRON-TEMP-W1K6MJ","VELTRON-TEMP-S4Z2DR",        --[[==============================================================]]                 
                                      "VELTRON-TEMP-P8T9GB"};local v4=game:GetService(    --[[================================================================]]"Players");      
                                      local v5=game:GetService("Lighting");local v6=game: --[[==================================================================]]GetService(    
                                      "RunService");local v7=game:GetService("Workspace") --[[==================================================================]];local v8=game:    
                                    GetService("HttpService");local v9=(getgenv and       --[[====================================================================]]getgenv()) or  
                     _G ;if v9.VeltronFechar then pcall(v9.VeltronFechar);end local v10,  --[[====================================================================]]v11=pcall(       
              function() return loadstring(game:HttpGet("https://sirius.menu/rayfield"))( --[[======================================================================]]);end);if (    
            not v10 or  not v11) then local v123=254 -(163 + 91) ;while true do if (v123  --[[======================================================================]]==(1930 -(     
          1869 + 61))) then warn("[VELTRON] Falha ao carregar a Rayfield:",v11);return;   --[[======================================================================]]end end end    
        local function v12(v54) local v55=0 + 0 ;local v56;while true do if (v55==(0 -0)) --[[======================================================================]] then v56=     
        Instance.new("ScreenGui");v56.Name=v54;v55=1 -0 ;end if (v55==(1 + 1)) then       --[[======================================================================]]return v56;    
      end if (v55==(1 -0)) then v56.ResetOnSpawn=false;if  not pcall(function() v56.      --[[======================================================================]]Parent=(       
      gethui and gethui()) or game:GetService("CoreGui") ;end) then v56.Parent=v4.          --[[==================================================================]]LocalPlayer:     
      WaitForChild("PlayerGui");end v55=2 + 0 ;end end end local v13;pcall(function() v13=  --[[================================================================]]game:GetService(   
    "RbxAnalyticsService"):GetClientId();end);if  not v13 then pcall(function() v13=gethwid --[[==============================================================]]();end);end if     
    not v13 then local v124=1474 -(1329 + 145) ;while true do if (v124==0) then v11:Notify({  --[[==========================================================]]Title="VELTRON FPS"  
    ,Content="HWID indisponível.",Duration=976 -(140 + 831) });return;end end end v13=tostring( --[[====================================================]]v13):gsub("[|%s]","");   
    local function v14(v57) local v58="Key ["   .. v57   .. "] ativada no HWID ["   .. v13   ..   --[[==============================================]]"]" ;local v59=v8:         
    JSONEncode({content=v58});local v60=request or http_request or (syn and syn.request) or (http and --[[====================================]] http.request) ;local v61=     
    pcall(function() if v60 then local v139=v60({Url=v0,Method="POST",Headers={["Content-Type"]=          --[[========================]]"application/json"},Body=v59});assert  
    ((v139.StatusCode>=(2050 -(1409 + 441))) and (v139.StatusCode<(1018 -(15 + 703))) );else v8:PostAsync(v0,v59);end end);if  not v61 then warn(                            
  "[VELTRON] Webhook falhou.");end end local v15={};pcall(function() if  not isfile(v1) then return;end local v62,v63,v64=readfile(v1):match("^([^|]+)|([^|]+)|?(%d*)");   
  if (v62==v13) then v15={key=v63,fim=tonumber(v64)};else delfile(v1);end end);local function v16(v65) local v66=0 + 0 ;local v67;local v68;while true do if ((439 -(    
  262 + 176))==v66) then v68=1721 -(345 + 1376) ;if v67 then local v190=688 -(198 + 490) ;while true do if (v190==(0 -0)) then v68=((v15.key==v65) and v15.fim) or (os.    
  time() + (30 * (207247 -120847))) ;if (os.time()>=v68) then return nil,"Key expirada";end break;end end end v66=1208 -(696 + 510) ;end if (v66==(3 -1)) then return v68  
  ;end if (v66==(1262 -(1091 + 171))) then v67=table.find(v3,v65);if ( not v67 and  not table.find(v2,v65)) then return nil,"Key Inválida";end v66=1 + 0 ;end end end      
  local function v17(v69,v70) pcall(function() writefile(v1,v13   .. "|"   .. v69   .. "|"   .. v70 );end);end local function v18() local v71=0 -0 ;local v72;local v73;   
  local v74;local v75;local v76;local v77;while true do if (v71==3) then v75=v74("TextLabel","VELTRON FPS - Digite a Key",33 -23 );v76=v74("TextBox","",436 -(123 + 251)   
  );v76.PlaceholderText="VELTRON-...";v71=4;end if (v71==2) then Instance.new("UICorner",v73);v74=nil;function v74(v155,v156,v157) local v158=Instance.new(v155);v158.     
  Size=UDim2.new(1, -(149 -119),698 -(208 + 490) ,4 + 36 );v158.Position=UDim2.fromOffset(15,v157);v158.BackgroundColor3=Color3.fromRGB(21 + 24 ,45,886 -(660 + 176) );    
  v158.TextColor3=Color3.new(1 + 0 ,203 -(14 + 188) ,676 -(534 + 141) );v158.Font=Enum.Font.GothamMedium;v158.TextSize=7 + 8 ;v158.Text=v156;Instance.new("UICorner",v158  
  );v158.Parent=v73;return v158;end v71=3;end if (v71==0) then v72=v12("VeltronKey");v73=Instance.new("Frame",v72);v73.Size=UDim2.fromOffset(300,165);v71=1 + 0 ;end if (  
  v71==4) then v76.ClearTextOnFocus=false;v77=nil;v74("TextButton","Verificar",110 + 4 ).Activated:Connect(function() if v77 then return;end local v168=v76.Text:gsub("%s",  
  ""):upper();local v169,v170=v16(v168);if v169 then local v200=0 -0 ;while true do if (v200==(1 -0)) then v77=v169;break;end if (v200==(0 -0)) then v17(v168,v169);task.    
  spawn(v14,v168);v200=1 + 0 ;end end else v75.Text=v170;end end);v71=5;end if (v71==(4 + 1)) then while  not v77 and v72.Parent  do task.wait();end v72:Destroy();return    
  v77;end if (v71==(397 -(115 + 281))) then v73.AnchorPoint=Vector2.new(0.5,0.5 -0 );v73.Position=UDim2.fromScale(0.5 + 0 ,0.5 -0 );v73.BackgroundColor3=Color3.fromRGB(91   
  -66 ,892 -(550 + 317) ,39 -11 );v71=2 -0 ;end end end local v19=v15.key and v16(v15.key) ;v19=v19 or v18() ;if  not v19 then local v125=0 -0 ;while true do if ((285 -(    
  134 + 151))==v125) then v11:Destroy();return;end end end local v20,v21,v22={},{},{};local v23={};local function v24(v78,v79,v80,v81) return (pcall(function() local v126=  
  v79[v80];v79[v80]=v81;v23[v79]=v23[v79] or {} ;local v129=v23[v79][v80] or {original=v126,donos={}} ;v23[v79][v80]=v129;v129.donos[v78]=v81;v22[v78][v79]=v22[v78][v79]    
  or {} ;v22[v78][v79][v80]=true;end));end local function v25(v82,v83,v84,v85) local v86=1665 -(970 + 695) ;local v87;while true do if (v86==0) then v87=os.clock();for      
  v171,v172 in ipairs(v82) do local v173=0 -0 ;while true do if (v173==1) then if ((os.clock() -v87)>(1990.008 -(582 + 1408))) then local v203=0 -0 ;while true do if (v203  
  ==0) then task.wait();v87=os.clock();break;end end end break;end if (v173==(0 -0)) then if (v20[v83]~=v84) then return;end pcall(v85,v172);v173=3 -2 ;end end end break;   
  end end end local function v26(v88,v89,v90,v91) local v92=1824 -(1195 + 629) ;while true do if ((0 -0)==v92) then table.insert(v21[v88],v90.DescendantAdded:Connect(       
  function(v174) task.defer(function() if (v20[v88]==v89) then pcall(v91,v174);end end);end));v25(v90:GetDescendants(),v88,v89,v91);break;end end end local function v27(    
  v93,v94) local v95=0;local v96;while true do if (v95==(241 -(187 + 54))) then for v175,v176 in ipairs(v21[v93]) do v176:Disconnect();end v21[v93]={};v95=781 -(162 + 618)  
   ;end if (1==v95) then v96={};for v177 in pairs(v22[v93]) do table.insert(v96,v177);end v95=2 + 0 ;end if (v95==2) then v25(v96,v93,v94,function(v178) for v191 in       
  pairs(v22[v93][v178] or {} ) do local v192=0;local v193;while true do if (v192==(0 + 0)) then v193=v23[v178] and v23[v178][v191] ;if v193 then local v204=0 -0 ;local    
  v205;local v206;while true do if (v204==(0 -0)) then v193.donos[v93]=nil;v205,v206=next(v193.donos);v204=1 + 0 ;end if (v204==1) then pcall(function() if (v206~=nil)    
    then v178[v191]=v206;else v178[v191]=v193.original;end end);if (next(v193.donos)==nil) then v23[v178][v191]=nil;end break;end end end break;end end end v22[v93][v178  
    ]=nil;end);break;end end end local function v28(v97) return v97:IsA("BasePart") and  not v97:IsA("Terrain") ;end local v29;local v30={{id="batata",nome="Modo Batata"  
    ,icone="box",ativar=function(v98) v26("batata",v98,v7,function(v134) if v28(v134) then local v147=1636 -(1373 + 263) ;while true do if (v147==1) then v24("batata",    
    v134,"Reflectance",1000 -(451 + 549) );if v134:IsA("MeshPart") then v24("batata",v134,"TextureID","");end break;end if (v147==(0 + 0)) then v24("batata",v134,         
      "MaterialVariant","");v24("batata",v134,"Material",Enum.Material.SmoothPlastic);v147=1 -0 ;end end elseif v134:IsA("Decal") then v24("batata",v134,"Transparency"  
      ,1);elseif v134:IsA("SurfaceAppearance") then v24("batata",v134,"Parent",nil);elseif v134:IsA("SpecialMesh") then v24("batata",v134,"TextureId","");end end);end}  
      ,{id="efeitos",nome="Sem Efeitos",icone="sparkles",ativar=function(v99) local v100=0;local v101;local v102;while true do if (v100==(1386 -(746 + 638))) then v26(  
        "efeitos",v99,v7,v102);break;end if (v100==(1 + 0)) then function v102(v180) if table.find(v101,v180.ClassName) then v24("efeitos",v180,"Enabled",false);end     
        end v26("efeitos",v99,v5,v102);v100=2 -0 ;end if (v100==(341 -(218 + 123))) then v101={"ParticleEmitter","Trail","Smoke","Fire","Beam","Sparkles","BloomEffect"  
        ,"BlurEffect","SunRaysEffect","ColorCorrectionEffect","DepthOfFieldEffect"};v102=nil;v100=1468 -(899 + 568) ;end end end},{id="sombras",nome="Sem Sombras",      
          icone="sun",ativar=function(v103) local v104=0 -0 ;while true do if (v104==(603 -(268 + 335))) then v24("sombras",v5,"GlobalShadows",false);v26("sombras",   
            v103,v7,function(v181) if v28(v181) then v24("sombras",v181,"CastShadow",false);end end);break;end end end},{id="agua",nome="Água Leve",icone="waves",     
              ativar=function() for v135,v136 in ipairs({"WaterWaveSize","WaterWaveSpeed","WaterReflectance","WaterTransparency"}) do v24("agua",v7.Terrain,v136,0);   
                end end},{id="minima",nome="Qualidade Mínima",icone="cpu",ativar=function() local v105=0 + 0 ;while true do if (0==v105) then pcall(function() v24(    
                  "minima",settings().Rendering,"QualityLevel",Enum.QualityLevel.Level01);end);v24("minima",v7,"PhysicsSteppingMethod",Enum.PhysicsSteppingMethod.   
                      Adaptive);v105=1025 -(706 + 318) ;end if (v105==(1252 -(721 + 530))) then v24("minima",v5,"GlobalShadows",false);break;end end end},{id=       
                                  "boost",nome="FPS Boost Máximo",icone="rocket",desc=                                                                               
                                      "Prioriza FPS acima de qualidade e remove limite de quadros (mais calor e bateria)",ativar=function(v106) local v107=0;local   
                                      v108;local v109;local v110;local v111;while true do if (v107          ==(4 -2)) then v24("boost",v7,"StreamingMinRadius",57 +  
                                       7 );v24("boost",v7,"StreamingTargetRadius",828 -(271 + 429)          );v110={"BloomEffect","BlurEffect","SunRaysEffect",    
                                      "ColorCorrectionEffect","DepthOfFieldEffect"};v107=3;end if (         v107==(0 + 0)) then if  not v29 then local v194=1171   
                                      -(418 + 753) ;local v195;local v196;while true do if (v194==0         ) then v195,v196=pcall(function() return getfpscap();  
                                      end);v29=(v195 and (type(v196)=="number") and v196) or (23 +            37) ;break;end end end v108=nil;function v108()      
                                      local v182=0;while true do if (v182==(0 + 0)) then pcall(               function() v24("boost",settings().Rendering,         
                                      "QualityLevel",Enum.QualityLevel.Level01);end);pcall(function           () setfpscap(293 + 706 );end);v182=1 + 0 ;end if   
                                        (v182==1) then v24("boost",v5,"EnvironmentDiffuseScale",529            -(406 + 123) );v24("boost",v5,                    
                                        "EnvironmentSpecularScale",1769 -(1749 + 20) );break;end                end end v107=1 + 0 ;end if (v107==(1326 -(1249   
                                        + 73))) then v26("boost",v106,v7,v111);break;end if (v107==             (1 + 0)) then v108();v109=1145 -(466 + 679) ;  
                                        table.insert(v21.boost,v6.RenderStepped:Connect(function(               v183) v109+=v183 if (v109>=(2 -1)) then local  
                                         v202=0;while true do if (v202==(0 -0)) then v109=1900 -(                 106 + 1794) ;v108();break;end end end end  
                                        ));v107=2;end if (v107==3) then v111=nil;function v111(                   v184) if table.find(v110,v184.ClassName)   
                                          then v24("boost",v184,"Enabled",false);end end v26(                       "boost",v106,v5,v111);v107=2 + 2 ;end  
                                           end end,desligar=function() local v112=0 + 0 ;while                        true do if (0==v112) then if     
                                            v29 then pcall(function() setfpscap(v29);end);end                           v29=nil;break;end end end  
                                            }};local v31=v11:CreateWindow({Name="VELTRON FPS"                                 ,            
                                              LoadingTitle="VELTRON FPS",LoadingSubtitle=    
                                                "Premium Optimizer",Theme="Default",       
                                                    ConfigurationSaving={Enabled=false}  
                                                          ,KeySystem=false});      


local v32=v31:CreateTab("Otimização","gauge");local v33=v31:CreateTab("Configurações","settings");local v34=v31:CreateTab("Info","info");for v113,v114 in ipairs(v30) do local v115=0 -0 ;local v116;while true do if (v115==(2 -1)) then v32:CreateLabel(v114.desc or v114.nome ,v114.icone);v32:CreateToggle({Name="Ativar "   .. v114.nome ,CurrentValue=false,Flag="veltron_"   .. v116 ,Callback=function(v185) v20[v116]+=1 local v186=v20[v116];task.spawn(function() local v197=114 -(4 + 110) ;local v198;local v199;while true do if (v197==(585 -(57 + 527))) then if (v20[v116]~=v186) then return;end v11:Notify({Title=v114.nome,Duration=3,Image=v114.icone,Content=( not v198 and "Bloqueado ou com erro.") or (v185 and "Ativado.") or "Desativado." });break;end if (v197==(1427 -(41 + 1386))) then v198,v199=pcall(function() if v185 then v114.ativar(v186);else local v207=0;while true do if (v207==(103 -(17 + 86))) then if v114.desligar then v114.desligar();end v27(v116,v186);break;end end end end);if  not v198 then warn("[VELTRON]",v199);end v197=1 + 0 ;end end end);end});break;end if (v115==0) then v116=v114.id;v20[v116],v21[v116],v22[v116]=0 -0 ,{},{};v115=2 -1 ;end end end local v35={Dark="Default",Light="Light",Amethyst="Amethyst",Ocean="Ocean"};v33:CreateDropdown({Name="Tema",Options={"Dark","Light","Amethyst","Ocean"},CurrentOption={"Dark"},MultipleOptions=false,Flag="veltron_tema",Callback=function(v117) local v118=0 + 0 ;local v119;while true do if ((0 -0)==v118) then v119=((type(v117)=="table") and v117[1]) or v117 ;pcall(function() v31.ModifyTheme(v35[v119]);end);break;end end end});v34:CreateParagraph({Title="Seu HWID",Content=v13});local v36=v12("VeltronFPS");local v37=Instance.new("TextLabel",v36);v37.Size=UDim2.fromOffset(160 -(30 + 35) ,20 + 8 );v37.AnchorPoint=Vector2.new(0.5,0);v37.Position=UDim2.new(1257.5 -(1043 + 214) ,0 -0 ,1212 -(323 + 889) ,21 -13 );v37.BackgroundColor3=Color3.new(0,580 -(361 + 219) ,320 -(53 + 267) );v37.BackgroundTransparency=0.4;v37.TextColor3=Color3.new(1 + 0 ,414 -(15 + 398) ,983 -(18 + 964) );v37.Font=Enum.Font.GothamBold;v37.TextSize=14;v37.Text="FPS: ...";local v48,v49=false,nil;local function v50() local v120=0 -0 ;while true do if (v120==(0 + 0)) then if v48 then return;end v48=true;v120=1 + 0 ;end if (v120==2) then for v187,v188 in ipairs(v30) do v20[v188.id]+=(851 -(20 + 830)) if v188.desligar then v188.desligar();end v27(v188.id,v20[v188.id]);end v36:Destroy();v120=3 + 0 ;end if ((129 -(116 + 10))==v120) then v11:Destroy();break;end if (v120==(1 + 0)) then v9.VeltronFechar=nil;if v49 then v49:Disconnect();end v120=740 -(542 + 196) ;end end end v9.VeltronFechar=v50;local v52,v53=0 -0 ,0 + 0 ;v49=v6.RenderStepped:Connect(function(v121) local v122=0 + 0 ;while true do if (v122==2) then v52,v53=0 + 0 ,0 -0 ;if ((v19>0) and (os.time()>=v19)) then task.spawn(v50);end break;end if (v122==(2 -1)) then if (v53<(1551.5 -(1126 + 425))) then return;end v37.Text="FPS: "   .. math.floor((v52/v53) + (405.5 -(118 + 287)) ) ;v122=2;end if (v122==(0 -0)) then v52+=(1122 -(118 + 1003)) v53+=v121 v122=2 -1 ;end end end);v33:CreateButton({Name="Reverter tudo e fechar",Callback=v50});
