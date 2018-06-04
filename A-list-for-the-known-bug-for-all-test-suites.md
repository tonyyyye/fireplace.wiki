This is a memo for failed test cases and I am finding ways to Automate cases.

1 https://github.com/jleclanche/fireplace/issues/443 : 
    When ("KAR_077") silvermoon portal summons dire_wolf_alpha (2/2/2), the target minion does not +2/+2

2 There is currently no means to identify Wild and Standard cards. 

3 https://github.com/jleclanche/fireplace/issues/450 Secrets with Lord Jaraxxus 
  Redemption("EX1_136")
  Snipe("EX1_609")
  ANY SECRET ELSE?

4 solemn_vigil
def test_solemn_vigil():
	game = prepare_empty_game()
	vigil = game.player1.hand[0]
	vigil2 = game.player2.give("BRM_001")

	wisp1 = game.player2.summon(WISP)
	game.player1.give(MOONFIRE).play(target=wisp1)
	assert vigil.cost == 4
	game.end_turn()
	assert vigil.cost == 5
class BRM_001:
	"""Solemn Vigil"""
	play = Draw(CONTROLLER) * 2
	cost_mod = -Attr(GAME, GameTag.NUM_MINIONS_KILLED_THIS_TURN)
	events = TURN_END.on(Buff(SELF, "BRM_001e"))


class BRM_001e:
	cost = SET(5)
 
This could work don't know why