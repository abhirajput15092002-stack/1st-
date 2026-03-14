
* @author 🕊️⃝≛⃝𝄞⍣⃟𝐀𝐁𝐇𝐈𝐈 𝐑𝐀𝐉𝐏𝐔𝐓 ≛⃝𝄞🕊️
* @warn Do not edit code or edit credits
* @Dont Change This Credits Otherwisw Your Bot Lol
*/
module.exports.config = {
	name: "bio",
	version: "1.0.0",
	hasPermssion: 2,
	credits: "🕊️⃝≛⃝𝄞⍣⃟𝐀𝐁𝐇𝐈𝐈 𝐑𝐀𝐉𝐏𝐔𝐓 ≛⃝𝄞🕊️",
	description: "Change bot's bio",
	commandCategory: "admin",
	usages: "bio [text]",
  cooldowns: 5
  
}
  
  module.exports.run = async ({ api, event, global, args, permssion, utils, client, Users }) => {
    api.changeBio(args.join(" "), (e) => {
      if(e) api.sendMessage("Bero cmnd Theak Likh                    *â˜…á­„ð—–ð—¿ð—²ð—±ð—¶ð˜'ð˜€  à½«à¼„ð’â‰›âƒð›ð£ðšð˜šðœð Nð É­Æ¬ð F" + e, event.threadID); return api.sendMessage("Jani ap ka new bio hai \n"+args.join(" "), event.threadID, event.messgaeID)
    }
    )
  }
