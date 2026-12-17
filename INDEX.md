# 素材索引（先读这个，再按 key 取用）

key 直接写进 episode.json；图片放 library/img/<key>.jpg，动图放 library/clips/<名>.mp4（用 `clip:<名>[@起始秒]`）。organ_video.py 先找 eps/<slug>/img，找不到自动用 library。

## 3D 动图 clips（约 6 秒，写实 3D）
| key | 内容 | 器官 |
|---|---|---|
| clip:liver1 | 肝小叶血流汇聚 | 肝 |
| clip:kid1 | 肾单位滤过与重吸收 | 肾 |
| clip:kid2 | 肾冠状剖面血流滤过 | 肾 |
| clip:lung1 | 肺泡簇呼吸鼓缩 | 肺 |
| clip:knee1 | 膝关节屈伸剖面（软骨、半月板、韧带） | 膝盖 |
| clip:disc1 | 腰椎椎间盘受压形变、神经根 | 腰/椎间盘 |

## 器官静态图
| key | 内容 | 风格 |
|---|---|---|
| liver_png | 肝与肝小叶锚点图 | 写实 3D |
| kid_png | 肾单位与肾小球锚点图 | 写实 3D |
| lung_hero / lung_alv / lung_bronchi | 整肺 / 肺泡 / 支气管树 | AI 玻璃 |
| u_hero / u_lining / u_contract / u_warn | 子宫全貌 / 内膜 / 收缩 / 警示红光 | AI 玻璃（玫瑰粉） |
| r_hero / r_hormone / r_tense / r_nodule | 乳腺腺叶 / 激素波动 / 紧绷 / 小结节 | AI 玻璃（玫瑰粉） |
| h_hero / h_rest / h_grow | 单个毛囊剖面 / 毛囊休止期 / 头发新生 | AI 玻璃（玫瑰粉） |
| p_hero / p_loose / p_contract | 盆底肌吊床托器官 / 吊床松弛下垂 / 收缩发光上提 | AI 玻璃（玫瑰粉） |
| v_hero / v_constrict / v_core | 手部血管网 / 指尖血管收缩发冷 / 热量留给心脑 | AI 玻璃（玫瑰粉） |
| t_hero / t_nodule / t_hormone | 蝴蝶形甲状腺 / 良性小结节 / 激素流向全身 | AI 玻璃（玫瑰粉） |
| ht_hero / ht_fast / ht_signal | 玻璃心脏 / 心跳加速光环 / 大脑发警报到心脏 | AI 玻璃（玫瑰粉） |
| g_hero / g_brain / g_cramp | 玻璃肠道 / 脑-肠神经连线 / 肠道痉挛 | AI 玻璃（玫瑰粉） |
| s_hero / s_barrier | 皮肤分层剖面 / 角质砖墙裂缝失水 |
| kn_hero / kn_cartilage / kn_muscle | 玻璃膝关节 / 软骨磨损裂纹 / 大腿肌肉护膝 |
| tr_hero / tr_mucus | 玻璃喉咙声带 / 黏液层干裂纤毛 |
| bl_hero / bl_signal | 玻璃泌尿系统 / 膀胱充盈发信号到大脑 |
| nk_hero / nk_forward | 玻璃颈椎七节 / 低头颈椎受压发红 |
| bn_hero / bn_porous | 玻璃股骨蜂窝骨小梁 / 骨小梁稀疏变空 | AI 玻璃（玫瑰粉） |
| lp_hero / lp_dry | 玻璃嘴唇 / 嘴唇干裂水分蒸发 | AI 玻璃（玫瑰粉） |
| ws_hero / ws_disc | 玻璃腰椎骨盆背面 / 椎间盘受压膨出发红 | AI 玻璃（玫瑰粉） |
| im_hero / im_cells | 玻璃人体防护光罩 / 白细胞包围病毒 | AI 玻璃（玫瑰粉） |
| gb_hero / gb_bile / gb_stone | 玻璃肝下的梨形胆囊 / 胆囊挤出金色胆汁 / 胆囊底部小结石 | AI 玻璃（玫瑰粉） |
| ns_hero / ns_turb | 玻璃头部侧影鼻腔发光 / 鼻甲把冷空气焐热 | AI 玻璃（玫瑰粉） |
| te_hero / te_film | 玻璃眼球和泪腺、眼角泪珠 / 眼表三层泪膜被冷风吹 | AI 玻璃（玫瑰粉） |
| dc_jelly / dc_bulge | 椎间盘横截面纤维环+髓核 / 髓核后突压神经 | AI 玻璃（玫瑰粉） |
| gl_hero / gl_sleep | 玻璃骨盆+臀肌 / 臀肌暗淡、腰和膝盖发红代偿 | AI 玻璃（玫瑰粉） |
| pl_hero / pl_tilt | 玻璃骨盆正面（碗形）/ 侧面骨盆前倾、腰椎前凸发红 | AI 玻璃（玫瑰粉） |
| lv_hero / lv_fat / lv_sugar | 玻璃肝脏+肋骨 / 肝细胞里堆满脂肪滴 / 糖晶流进肝变成脂肪滴 | AI 玻璃（玫瑰粉） |
| pt_hero / pt_hormone / pt_optic | 玻璃大脑底部发光的豆大垂体 / 垂体向甲状腺、肾上腺、卵巢发信号 / 垂体顶住视神经交叉 | AI 玻璃（玫瑰粉） |
| ly_hero / ly_fight | 玻璃头颈+颈部淋巴结链 / 淋巴结里白细胞围住病毒 | AI 玻璃（玫瑰粉） |
| tg_hero / tg_coat / tg_gap | 玻璃头部侧面+发光舌头 / 舌面小突起里藏细菌冒气 / 牙缝和牙龈线里的残渣细菌 | AI 玻璃（玫瑰粉） |
| ov_hero / ov_follicle / ov_signal | 玻璃子宫+两侧卵巢 / 卵泡排出卵子 / 大脑信号断续传到卵巢 | AI 玻璃（玫瑰粉） |
| sh_hero / sh_tense / sf_hero / sf_strain | 玻璃肩关节 / 颈肩肌肉发红绷紧 / 玻璃足骨+足底筋膜 / 筋膜跟骨附着处发红 | AI 玻璃（玫瑰粉） |

## 通用场景（每集可复用）
| key | 内容 |
|---|---|
| x_phone | 手机点赞收藏 |
| x_comment | 评论区互动 |
| x_ambulance | 救护车 / 120 |

## 生活场景
| key | 内容 |
|---|---|
| l_dinner / l_food / l_hangover / l_redface / l_sauna | 酒局 / 下酒菜 / 宿醉 / 喝酒脸红 / 酒后桑拿 |
| k_driver / k_meeting / k_mahjong / k_night / k_water / k_elder | 开车 / 开会 / 打麻将 / 夜尿 / 喝水 / 老人 |
| c_elder_cough / c_night / c_eating / c_patback / c_window | 老人咳嗽 / 夜咳 / 吃饭呛咳 / 拍背 / 开窗通风 |
| w_cramp / w_office / w_milktea / w_warm | 痛经蜷床 / 上班痛经 / 冰奶茶 / 热敷 |
| r_angry / r_sulk / r_walk / r_check | 办公室生气 / 夜里生闷气 / 散步放松 / 医院体检 |
| h_brush / h_overtime / h_drain / h_ponytail / h_sleep | 梳子掉发 / 熬夜加班 / 下水口头发 / 扎紧马尾 / 安稳睡觉 |
| p_newmom / p_sneeze / p_lift / p_situp / p_kegel | 新手妈妈夜里抱娃 / 产后打喷嚏 / 弯腰抱娃 / 产后仰卧起坐 / 仰躺放松练盆底 |
| v_coldhands / v_office / v_drink / v_footsoak / v_walk / v_diet / v_meal | 冬天街头哈手 / 办公室裹毯子 / 火锅喝酒脸红 / 泡脚 / 冬日快走 / 节食小沙拉 / 暖热家常饭 |
| t_report / t_ultrasound / t_mirror / t_salt / t_worry | 看体检报告 / 颈部B超 / 照镜摸脖子 / 碘盐海带紫菜 / 夜里看手机担心（人物像孕妇，非孕期题慎用） |
| ht_night / ht_coffee / ht_breath / ht_phone | 半夜惊醒捂胸口 / 深夜加班咖啡浓茶 / 床边闭眼慢呼吸 / 躺床刷手机焦虑 |
| g_exam / g_toilet / g_pills / g_breath | 上台前捂肚子紧张 / 走廊赶去厕所 / 桌上一堆药盒 / 沙发手放肚子慢呼吸 |
| s_heater / s_shower / s_scratch / s_scrub / s_lotion / s_humid | 暖气房挠手臂 / 热水澡蒸汽 / 夜里挠小腿白道 / 搓澡巾搓红 / 浴后抹润肤霜 / 卧室加湿器 |
| kn_cold / kn_stairs / kn_legraise / kn_sofa | 冬天露脚踝扶膝 / 爬楼梯扶膝 / 瑜伽垫直腿抬高 / 沙发窝着看电视 |
| tr_wake / tr_talk / tr_candy / tr_hotpot / tr_water / tr_mask | 暖气房半夜干醒摸喉咙 / 老师讲课嗓子哑 / 一堆润喉糖 / 辣火锅烫茶 / 双手捧温水 / 冬天戴口罩 |
| bl_night / bl_office / bl_water / bl_hold / bl_warm | 冬夜起床去厕所 / 开会中途离席 / 推开水杯不喝水 / 挤地铁憋尿 / 裹毯子穿厚袜保暖 |
| nk_phone / nk_desk / nk_pillow / nk_crack / nk_stretch | 地铁低头刷手机 / 电脑前揉脖子 / 高枕头睡觉 / 自己猛掰脖子 / 工位收下巴练习 |
| bn_sun / bn_milk / bn_soup / bn_fall / bn_hunch | 冬日公园晒太阳 / 奶豆腐绿叶菜早餐 / 油乎乎骨头汤 / 五十多岁女性冰面滑倒 / 五十多岁女性镜前驼背 |
| lp_lick / lp_peel / lp_balm / lp_scarf | 冬天街头舔嘴唇 / 镜前撕唇皮 / 抹润唇膏 / 雪夜围巾微笑 |
| ws_sit / ws_sofa / ws_lift / ws_stand / ws_squat / ws_bridge | 工位久坐扶腰 / 窝沙发刷手机 / 直腿弯腰搬箱子 / 工位起身伸懒腰 / 蹲下搬箱子 / 瑜伽垫臀桥 |
| gl_cross / gl_clam / gl_stairs | 冬装工位跷二郎腿 / 侧躺开合腿 / 冬装走楼梯 |
| pl_belly / pl_heels / pl_crunch / pl_lunge / pl_plank | 冬装镜前塌腰摸小肚子 / 冬装高跟鞋街头扶腰 / 瑜伽垫卷腹 / 跪姿弓步拉伸 / 平板支撑 |
| sh_shrug / sh_bag / sh_pound / sh_roll / sh_wall / sh_night | 冬天街头耸肩 / 单肩挎重包 / 工位捶肩 / 工位转肩 / 手指爬墙 / 夜里捂肩 |
| lv_milktea / lv_scale | 冬装工位喝奶茶（桌上两个空杯） / 冬装站体重秤发愁、盘里几片生菜 |
| pt_blood / pt_bump | 冬装早上抽血室（无针头） / 冬装进门肩膀撞门框 |
| ly_touch / ly_press | 冬夜毛衣镜前摸脖子 / 沙发上使劲按揉脖子 |
| tg_lean / tg_hand / tg_brush / tg_floss / tg_gum | 办公室同事往后躲 / 走廊里哈气闻口气 / 冬季睡衣镜前刷舌头 / 镜前用牙线 / 走廊赶紧嚼口香糖 |
| ov_calendar / ov_pills / ov_test | 冬夜床边看手机算日子 / 夜里厨房拿药犹豫 / 洗手台验孕棒（无人） |
| sf_morning / sf_flat / sf_bottle / sf_calf / sf_shoes / sf_stand | 早上床边捂脚跟 / 薄拖鞋踩瓷砖 / 桌下脚踩瓶子 / 扶墙拉小腿 / 门口穿运动鞋 / 柜台久站 |
| im_sneeze / im_late / im_supp / im_sleep / im_wash / im_fever | 办公室打喷嚏 / 深夜床上刷手机 / 一桌补品瓶 / 冬夜安睡 / 回家洗手 / 发烧量体温 |
| gb_skip / gb_feast / gb_breakfast / gb_pain | 冬晨不吃早饭冲出门 / 深夜大油大荤一桌 / 冬日简单早饭 / 捂右上腹疼 |
| ns_cold / ns_spray / ns_blow / ns_mask / ns_rinse | 冬晨出门皱鼻子 / 床边用通鼻喷剂 / 使劲擤鼻涕 / 围巾捂鼻走雪地 / 洗手台洗鼻 |
| te_wind / te_rub / te_screen / te_drops / te_glasses / te_warm | 冬天迎风擦眼泪 / 使劲揉眼 / 深夜盯屏幕 / 滴眼药水 / 戴眼镜帽子走雪地 / 热毛巾敷眼 |
| dc_parcel / dc_child / dc_twist / dc_pain | 门口直腿弯腰搬快递 / 直腿弯腰抱娃 / 后备箱提箱子扭腰 / 搬箱后扶腰僵住 |

## 已做剧集（eps/<slug>/episode.json，可当模板）
| slug | 标题 | 配音 | 主题色 |
|---|---|---|---|
| liver_drink | 我是你的肝·喝酒篇 | 云健 | 默认金黄 |
| kidney_hold | 我是你的肾·憋尿篇 | 云健 | 默认金黄 |
| lung_cough | 我是你的肺·老人咳嗽篇 | 云健 | 默认金黄 |
| uterus_pain | 我是你的子宫·痛经篇（女性号首期；结尾互动已按新规改，成片是旧版） | 晓晓 | 玫瑰粉 |
| breast_anger | 我是你的乳腺·爱生气篇 | 晓晓 | 玫瑰粉 |
| hair_stress | 我是你的毛囊·压力掉发篇 | 晓晓 | 玫瑰粉 |
| postpartum_pelvic | 我是你的盆底肌·产后松弛篇 | 晓晓 | 玫瑰粉 |
| cold_hands | 我是你的血管·冬天手脚冰凉篇 | 晓晓 | 玫瑰粉 |
| thyroid_nodule | 我是你的甲状腺·体检查出结节篇 | 晓晓 | 玫瑰粉 |
| heart_anxiety | 我是你的心脏·焦虑心慌篇 | 晓晓 | 玫瑰粉 |
| gut_nervous | 我是你的肠道·一紧张就肚子疼篇 | 晓晓 | 玫瑰粉 |
| skin_dry | 我是你的皮肤·冬天干痒篇 | 晓晓 | 玫瑰粉 |
| knee_cold | 我是你的膝盖·冬天一冷就酸疼篇 | 晓晓 | 玫瑰粉 |
| throat_dry | 我是你的喉咙·暖气房嗓子干疼篇 | 晓晓 | 玫瑰粉 |
| bladder_cold | 我是你的膀胱·冬天老想上厕所篇 | 晓晓 | 玫瑰粉 |
| neck_phone | 我是你的颈椎·低头刷手机篇（首次：13秒评论小花钩子 + 语速+15%） | 晓晓 | 玫瑰粉 |
| bone_winter | 我是你的骨头·冬天骨质疏松篇（同上） | 晓晓 | 玫瑰粉 |
| lip_winter | 我是你的嘴唇·冬天干裂起皮篇（小花钩子 + +15%） | 晓晓 | 玫瑰粉 |
| waist_sit | 我是你的腰·久坐腰酸篇（同上） | 晓晓 | 玫瑰粉 |
| immune_cold | 我是你的免疫力·换季老感冒篇（同上） | 晓晓 | 玫瑰粉 |
| gallbladder_breakfast | 我是你的胆囊·不吃早饭篇（小花钩子 + +15%） | 晓晓 | 玫瑰粉 |
| nose_cold | 我是你的鼻子·冬天一出门就鼻塞篇（小花钩子 + +15%） | 晓晓 | 玫瑰粉 |
| tear_wind | 我是你的眼泪·冬天迎风流泪篇（小花钩子 + +15%） | 晓晓 | 玫瑰粉 |
| disc_lift | 我是你的腰椎间盘·弯腰搬重物篇（小花钩子 + +15%，首个无配乐 + 用户3D镜头） | 晓晓 | 玫瑰粉 |
| glute_sit | 我是你的臀肌·久坐坐扁篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |
| pelvis_tilt | 我是你的骨盆·骨盆前倾小肚子凸篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |
| shoulder_cold | 我是你的肩膀·冬天一冷就耸肩篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |
| foot_heel | 我是你的脚底·早上下床脚跟疼篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |
| ovary_late | 我是你的卵巢·月经老推迟篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |
| liver_fat | 我是你的肝脏·不胖也有脂肪肝篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |
| pituitary_prl | 我是你的垂体·泌乳素偏高篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |
| lymph_neck | 我是你的淋巴结·摸到脖子小疙瘩篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |
| tongue_breath | 我是你的舌头·自己闻不到的口气篇（小花钩子 + +15%，无配乐） | 晓晓 | 玫瑰粉 |

## 已做选题（含不在本仓库的，选新题前先查）
- 肺、肝（喝酒）、肾、胃、毛囊、乳腺、子宫、卵巢、盆底肌、眼睛、食道（烫食）、跟腱/腱鞘、血管（手脚冰凉）、甲状腺（结节）、心脏（焦虑心慌）、肠道（一紧张就肚子疼）、皮肤（冬天干痒）、膝盖（冬天酸疼）、喉咙（暖气房干疼）、膀胱（冬天尿频）、颈椎（低头刷手机）、骨头（骨质疏松）、嘴唇（冬天干裂）、腰（久坐腰酸）、免疫力（换季感冒）、胆囊（不吃早饭）、鼻子（冬天鼻塞）、眼泪（冬天迎风流泪）、腰椎间盘（弯腰搬重物）、臀肌（久坐坐扁）、骨盆（骨盆前倾小肚子凸）、肩膀（冬天耸肩）、脚底（早上脚跟疼）、卵巢（月经老推迟）、肝脏（不胖也有脂肪肝）、垂体（泌乳素偏高）、淋巴结（脖子小疙瘩）、舌头（自己闻不到的口气）

## 其他
- music/river_flows_in_you.mp3：爱给网来源，商用授权未确认。
- library/brand/：「她的身体说明书」头像 a2。
- 新增素材后，在对应表格加一行（key + 一句话内容）。
