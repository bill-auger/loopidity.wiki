case SDLK_SPACE:    ToggleRecordingState()
case SDLK_KP0:      ToggleNextScene()
case SDLK_KP_ENTER: ToggleSceneIsMuted()
case SDLK_RETURN:   ToggleEditMode()
case SDLK_ESCAPE:   
{
  case KMOD_RCTRL:    Reset()
  case KMOD_RSHIFT:   ResetCurrentScene()
  default:            DeleteLastLoop()
}

case SDL_BUTTON_LEFT:      ToggleLoopIsMuted()
case SDL_BUTTON_MIDDLE:    DeleteLoop()
case SDL_BUTTON_RIGHT:     UNUSED
case SDL_BUTTON_WHEELUP:   IncLoopVol()
case SDL_BUTTON_WHEELDOWN: IncLoopVol()
