Locales allow you to edit (almost) any message that gets displayed to the console or player. Every player can use whichever locale they want to, and Cartographer automatically detects the locale they are using whenever they join the server, or change their locale in their settings. By default, Cartographer uses `en_us`.  
  
All locale files can be found in the `/plugins/Cartographer2/locale/` folder. Cartographer will regenerate all missing locale files that come by default. Delete the ones that you would like to regenerate and reload the plugin, either with `/cartographer reload` or by restarting the server.  

## Support locales
These locales come packaged with Cartographer by default.
- **English (US)** *en_us* (Default)
- **Pirate Speak** *en_pt*
- **Čeština** *cs_cz* translated by **ahdg6**
- **简体中文** *zh_cn* translated by **Renzotom**
- **繁體中文** *zh_tw* translated by **hou19960228**
- **Deutsch** *de_de* translated by **Tyeodor**
- **Türkçe** *tr_tr* translated by **NotAShelf**
- **Français** *fr_fr* translated by **Pymad**
- **Español (España)** *es_es* translated by **Bownser**
- **Italiano** *it_it* translated by **Domakingo**
- **Polski** *pl_pl* translated by **Gokuzzo**
- **Nederlands** *nl_nl* translated by **EnigmaKickz**
- **Magyar** *hu_hu* translated by **Tarazil**
- **Filipino** *fil_ph* translated by **Waren Gonzaga**
- **Русский (Russkiĭ)** *ru_ru* translated by **GEEKY\_\_** and **Vydumka**
- **한국어** *ko_kr* translated by **RedTrust**
- **Portugues** *pt_br* translated by **jeanlorencini**
- **Romanian (RO)** *ro_ro* translated by **RebelD**
- **Tiếng Việt (VN)** *vi_vn* translated by **badger_god** and **galaxyvietnam**
- **Bahasa Indonesia (Indonesia)** *id_id* translated by **Pettersins**
- **Català** *ca_es* translated by **guillelego**
- **Slovenčina** *sk_sk* translated by **foetkoYTjeW**
- **日本語** *ja_jp* translated by *ひゆ(HIYU)*
- **ქართული** *ka_ge* translated by *GMnodo*
- **Српски/Srpski** *sr_sp* translated by *xorxi*
- **Svenska (Sverige)** *sv_se* translated by *Elias❤*
- **Dansk (Danmark)** *da_dk* translated by *maniackdk*
- **Norsk (NO)** *nb_no* translated by *trikop*

## How to make a locale file
To create a custom locale file, copy the default file [here](https://github.com/BananaPuncher714/Cartographer2/blob/master/Cartographer2_Main/src/main/resources/data/locale/en_us.yml). You will need to set the `locale-code` to a code that identifies your locale from others. The messages themselves support a single string, or a string list. They also support PlaceholderAPI, if you have that installed. For color codes, you need to manually copy the section symbol(`§`) directly. If those do not work, then you need to use the sequence `\u00a7` instead. After you change the messages to your liking, drop it in the `/plugins/Cartographer2/locale/` folder and reload the plugin.  
  
If you'd like your locale file to be included with Cartographer, it must contain a translation for every player message. Generally, all command messages can be considered a player message.  

---

# **[Next: Palettes](https://github.com/BananaPuncher714/Cartographer2/wiki/Palettes)**