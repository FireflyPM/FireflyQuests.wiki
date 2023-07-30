Welcome to the FireflyQuests wiki!


API:

FireflyQuests()->new(“Quest Name”, $questcode, $ranks);  -> new quest
E.g 
<code> $questcode = $player = $this->getPlayers()->getPlayerByExactUUID() if ($player->hasJoinedFirstTime();){ $this->getServer()->broadcastMessage($player . “Has joined for the first time and unlocked the first time join quest”);
$ranks = “Default”
$FireFlyQuests()->new(“Joined for the first time”, $questcode, $ranks”);
</code>