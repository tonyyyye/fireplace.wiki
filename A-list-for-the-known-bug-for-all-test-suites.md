This is a memo for failed test cases and I am finding ways to Automate cases.

1 https://github.com/jleclanche/fireplace/issues/443 : 
    When ("KAR_077") silvermoon portal summons dire_wolf_alpha (2/2/2), the target minion does not +2/+2
   this may be fixed by a check-and-destroy case.

2 There is currently no means to identify Wild and Standard cards. 

3 https://github.com/jleclanche/fireplace/issues/450 Secrets with Lord Jaraxxus 
  Redemption("EX1_136")
  Snipe("EX1_609")
  ANY SECRET ELSE?

4 solemn_vigil cost does not restore 
  due to missing of player.minions_killed_this_turn in game.py

potential errors
test_wog.py L440 : sometimes unknown errors for unable to play.

check Lightspawn 455 after swap_health
check Sylvanas 655 Steal the buffed minion without aura
check Castspell
    OG_087 Servant of Yogg-Saro will not trigger Mana Wyrm
    OG_134:Yogg-Saron do spell cast for opponent when be stolen.