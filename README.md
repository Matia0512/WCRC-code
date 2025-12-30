# WCRC-code
# The code that i came in top 2 in WCRC 2025
# Python based
# Works with Gupitor program hub
# Mission :
  -to trace the ArUco marker that represents each number from 1 to 12
  -while tracing the marker, find apple trees and then distinguish apples which are ripen and whin are not
  -find the marker no.12 and tell how many apples are ripen and how many apples are not.

  
from pinkylib import Camera, Motor
from pinkylib import Buzzer
import time, math, os
import numpy as np
import cv2
from picamera2 import Picamera2
from pinkylib.yolo import Yolo

APPLE = 0

# ───────── 사용자 설정 ─────────
apple_check_markers = {1, 4, 7}        # 사과 인식 대상 마커
BUZZER_MARKER_ID    = 10                # APPLE 수만큼 버저 울릴 마커 ID
SNAPSHOT_DIR        = "./snapshots"   # 사진 저장 경로
os.makedirs(SNAPSHOT_DIR, exist_ok=True)

# ───────── 초기화 ─────────
pinky = Motor();  pinky.enable_motor();  pinky.start_motor()
cam   = Camera(); cam.set_calibration(); cam.start()
yolo  = Yolo();   yolo.set_model("./best.pt")
buzzer = Buzzer();buzzer.buzzer_start()

MOTOR_SPEED     = 60
MOVE_PER_CM     = 0.05
TURN_PER_DEGREE = 0.0025

TURN_PER_DEGREE_2 = 0.003   # 50,50 속도 기준  0.003  0.06  
MOVE_PER_CM_2     = 0.06
MOTOR_SPEED _2  = 50

# ───────── 마커 이동 계획 ─────────
target_id_list = [0,1,2,3,4,5,6,7,8,9,10,11,12]
target_id_index = 0
end_id = target_id_list[-1]

pose = {
    0: [-2, 1], 1: [3, 9], 2: [0, 1], 3: [6, 1], 4: [-1, 8],
    5: [1, 1], 6: [-5, 1], 7: [0, 8], 8: [0, 3], 9: [3, 1],
    10: [0, 3], 11: [1, 1], 12: [-3, 13]
}


marker_action_map = {
    0: ("right", 0.25), 1: ("right", 0.5), 2: ("right", 0.2),
    3: ("left", 0.4), 4: ("right", 0.5), 5: ("left", 0.5),
    6: ("right", 0.2), 7: ("right", 0.5), 8: ("right", 0.2),
    9: ("left", 0.6), 10: ("right", 0.5), 11: ("left", 0.6)
}
#marker_action_map = {
#    0: ("right", 0.25), 1: ("right", 0.6), 2: ("right", 0.2),  #원래 3번 0.4 9번 0.6
#    3: ("left", 0.49), 4: ("right", 0.47), 5: ("left", 0.5),  # 3번 0.43 원래 4번 0.5
#    6: ("right", 0.16), 7: ("right", 0.44), 8: ("right", 0.17), #6변 0.2 원래 7번 0.5  8번 0.2
#    9: ("left", 0.7), 10: ("right", 0.46), 11: ("left", 0.64)  #9번 0.61 원래 10번 0.5  11번 0.6
#}

# ───────── 함수 정의 ─────────
def find_apple(frame, marker_id):
    global APPLE
    clss, annotated = yolo.detect_yolo(frame)
    for c in clss:
        if c == 0:  # 사과 클래스
            APPLE += 1
    ts = time.strftime("%Y%m%d-%H%M%S")
    filename = f"{SNAPSHOT_DIR}/marker-{marker_id}-{ts}.jpg"
    cv2.imwrite(filename, annotated)
    print(f"[APPLE] snapshot saved → {filename}")
    print(f"[APPLE] 누적 인식 사과: {APPLE}")

def buzz_n_times(n, duration=0.2, pause=0.2):
    """버저를 n회 울림"""
    for i in range(n):
        print(f"[BUZZ] {i+1}/{n}")
        pinky.buzz_on()
        time.sleep(duration)
        pinky.buzz_off()
        time.sleep(pause)

def move_to_target_centered_x(aruco_x, aruco_z, target_x, target_z):
    dx_for_angle = aruco_x - target_x
    angle_deg = math.degrees(math.atan2(dx_for_angle, aruco_z))
    if angle_deg > 0:
        pinky.turn_right(MOTOR_SPEED, MOTOR_SPEED)
    else:
        pinky.turn_left(MOTOR_SPEED, MOTOR_SPEED)
    time.sleep(abs(angle_deg) * TURN_PER_DEGREE)
    pinky.stop()

    dx = target_x - aruco_x
    dz = target_z - aruco_z
    dist_cm = math.hypot(dx, dz)
    pinky.move(MOTOR_SPEED, MOTOR_SPEED)
    time.sleep(dist_cm * MOVE_PER_CM)
    pinky.stop()

def execute_marker_action(direction, rotate_time):
    if direction == "right":
        pinky.turn_right(MOTOR_SPEED, MOTOR_SPEED)
    elif direction == "left":
        pinky.turn_left(MOTOR_SPEED, MOTOR_SPEED)
    else:
        return
    time.sleep(rotate_time)
    pinky.stop()


no8 = 0
#pinky.move(MOTOR_SPEED, MOTOR_SPEED)
#time.sleep(1.8)
#pinky.stop(); time.sleep(0.1)
# ───────── 메인 루프 ─────────
while target_id_index < len(target_id_list):
    target_id = target_id_list[target_id_index]
    target_x, target_z = pose[target_id]
    print(f"\n[STEP] 목표 마커 {target_id} 이동 시작")

    frame = cam.get_frame()
    aruco_pose, _ = cam.detect_aruco_target(frame, target_id)


        

    if aruco_pose is None:
        pinky.turn_right(MOTOR_SPEED, MOTOR_SPEED)
        time.sleep(0.10)
        pinky.stop(); time.sleep(0.3)
        continue


    
    #if aruco_pose is None:
     #   pinky.turn_right(25, 25)
      #  while True:
       #     frame = cam.get_frame()
        #    aruco_pose, _ = cam.detect_aruco_target(frame, target_id)
         #   if aruco_pose is None :
          #      pass
           # else :
            #    pinky.stop(); time.sleep(0.2)
             #   break
              #  
        #continue
        

    aruco_x, aruco_z = aruco_pose[0], aruco_pose[2]
    
    if target_id == end_id:
        print("[STAGE 1] 마지막 마커 15cm 전 접근")
        move_to_target_centered_x(aruco_x, aruco_z, target_x, target_z+4) #원래숫자 2
        time.sleep(3)
        print("[STAGE 2] 마지막 마커 추가 10cm 접근")
        pinky.move(MOTOR_SPEED, MOTOR_SPEED)
        time.sleep(20 * MOVE_PER_CM)
        pinky.stop()
        print("[COMPLETE] 마지막 마커 접근 완료")
        break


    move_to_target_centered_x(aruco_x, aruco_z, target_x, target_z)
    
        
    # ──── 사과 인식 및 사진 저장 ────
    if target_id in apple_check_markers:
        print(f"[STEP] 마커 {target_id} 앞 → 사과 탐색")
        shot = cam.get_frame()
        find_apple(shot, target_id)

    # ──── 사과 수만큼 버저 울림 ────
    if target_id == BUZZER_MARKER_ID and APPLE > 0:
        print(f"[BUZZ] 사과 {APPLE}개 → 버저 {APPLE}회")
        buzzer.buzzer(APPLE)

    # ──── 회전 수행 ────
    
    direction, rt = marker_action_map.get(target_id, ("right", 0.7))
    execute_marker_action(direction, rt)
    time.sleep(0.15)
    no8 += 1
    if no8 == 10 :
        pinky.stop()
        time.sleep(0.3) 

    
    target_id_index += 1
    if target_id == end_id:
        print("[DONE] 모든 마커 처리 완료")
        break

# ───────── 종료 정리 ─────────
pinky.stop(); pinky.disable_motor(); cam.close()
