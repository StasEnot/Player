extends CharacterBody2D

var is_hurt = false
var SPEED = 155.0
const JUMP_VELOCITY = -450.0
const FRICTION = 2000
@onready var animPlayer = $AnimatedSprite2D
@onready var animationPlayer = $AnimationPlayer
enum {
	IDLE,
	FALL,
	ATTACK,
	ATTACK_1,
	MOVE,
	JUMP,
	LANDING,
	RUN,
	HURT,
	DEATH
}
var state = IDLE
var is_attack = false
var is_jump = false
var direction
var in_space = false
var current_speed_y
var player_pos
var is_runing = false
var health = 2
var is_death = false
var flip_h
var death_in_space = false

func _ready() -> void:
	Signals.connect("enemy_attack", Callable(self, "_on_damage_received"))

func _physics_process(delta: float) -> void:	
	#print(velocity.x, animationPlayer.current_animation)
	# гравітейшин
	if not is_on_floor():
		velocity += get_gravity() * delta
		current_speed_y = abs(velocity.y)	

	direction = Input.get_axis("Left", "Right")	
	if Input.is_action_just_pressed("Attack") and is_on_floor() and not in_space and not is_hurt and not is_death:
		is_attack = true
		state = ATTACK		
	elif Input.is_action_just_pressed("Jump") and is_on_floor() and not is_hurt and not is_death:
		velocity.y = JUMP_VELOCITY
		state = JUMP
	elif direction and not is_attack and not is_hurt and not is_death:
		flip_h = direction
		state = MOVE			
	elif not is_on_floor() and velocity.y > 0:
		in_space = true
		state = FALL
	elif in_space and is_on_floor() and not is_hurt and not is_death:
		state = LANDING				
	elif is_on_floor() and not is_attack and not is_hurt and not is_death:
		state = IDLE		
					
		
	match state:
		IDLE:
			state_idle(delta)
		JUMP:
			state_jump()	
		FALL:
			state_fall()	
		ATTACK:
			state_attack(delta) 
		ATTACK_1:
			state_sttack_1()	
		MOVE:
			state_move(direction) 
		LANDING:
			state_landing(delta)	
		RUN:
			state_run(direction)
		HURT:
			state_hurt()	
		DEATH:
			if not death_in_space:
				state_death()
			else:
				state_death_down()	
				
			
	move_and_slide()
	
	Signals.emit_signal("player_position_update", self.position)

func state_idle(delta):
	velocity.x = move_toward(velocity.x, 0, FRICTION * delta)
	animationPlayer.play("idle")
	
func state_jump():
	animationPlayer.play("jump")
	
func state_fall():
	animationPlayer.play("fall")

func state_attack(delta):
	velocity.x = move_toward(velocity.x, 0, FRICTION * delta)
	animationPlayer.play("attack")
	await animationPlayer.animation_finished
	state = ATTACK_1 
	
func state_sttack_1():
	animationPlayer.play("attack_invers")
	await animationPlayer.animation_finished
	is_attack = false		
		
func state_move(direction):		
	if direction < 0:
		animPlayer.flip_h = true
		$attackDirection.rotation_degrees = 180
	elif direction > 0:
		$attackDirection.rotation_degrees = 0
		animPlayer.flip_h = false 		
	if is_on_floor():
		if Input.is_action_pressed("Run") and is_on_floor():
			SPEED = 310.0
			animationPlayer.play("run")
		else:	
			SPEED = 155.0
			animationPlayer.play("walk")	
	velocity.x = direction * SPEED 	
	
func state_landing(delta):
	velocity.x = move_toward(velocity.x, 0, FRICTION * delta)
	if current_speed_y > 800:
		animationPlayer.speed_scale = clamp(current_speed_y / 2000, 0.3, 1.0)
		print("SUPER")
	animationPlayer.play("landing")
	await animationPlayer.animation_finished
	animationPlayer.speed_scale = 1
	in_space = false
	
func state_run(direction):
	SPEED = 310.0
	velocity.x = direction * SPEED 	

func state_hurt():
	velocity.x = move_toward(0, SPEED * -flip_h, FRICTION)
	animationPlayer.play("hurt")
	await animationPlayer.animation_finished
	is_hurt = false
	
func state_death():
	velocity.x = SPEED * -flip_h
	animationPlayer.play("death_in_space")
	await animationPlayer.animation_finished
	death_in_space = true
	print("DEATHHHHHHH SPACE")

func state_death_down():
	velocity.x = 0
	animationPlayer.play("death_down")
	await animationPlayer.animation_finished
	print("DEATHHHHHHH DOWN")
	queue_free()
	#print.bind("END").call_deferred()
	get_tree().change_scene_to_file.bind("res://start_menu/start_menu.tscn").call_deferred()
		
	
func _on_damage_received(damage):
	health -= damage
	if health <= 0:
		is_death = true
		state = DEATH
	else:
		is_hurt = true
		state = HURT	

		
func _on_hit_box_area_entered(area: Area2D) -> void:
	print("DAMAGE")
