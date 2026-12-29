<template><span class="controller-navigation" aria-hidden="true" /></template>

<script setup>
import { onBeforeUnmount, onMounted } from 'vue'

const SELECTABLE = [
  'a[href]',
  'button:not(:disabled)',
  'input:not(:disabled)',
  'select:not(:disabled)',
  'textarea:not(:disabled)',
  '[role="button"]:not([aria-disabled="true"])',
  '[role="tab"]:not([aria-disabled="true"])',
  '[tabindex]:not([tabindex="-1"])'
].join(',')

let animationFrame = 0
let previousButtons = []
let previousAxis = { x: 0, y: 0 }
let lastMoveAt = 0

function isTyping(target) {
  return target instanceof HTMLElement && (
    target.isContentEditable ||
    ['INPUT', 'TEXTAREA', 'SELECT'].includes(target.tagName)
  )
}

function getSelectableElements() {
  return [...document.querySelectorAll(SELECTABLE)].filter((element) => {
    return element instanceof HTMLElement &&
      element.getAttribute('aria-hidden') !== 'true' &&
      element.getClientRects().length > 0
  })
}

function focusDirection(direction) {
  const elements = getSelectableElements()
  if (elements.length === 0) return

  const active = document.activeElement
  if (!(active instanceof HTMLElement) || !elements.includes(active)) {
    elements[0].focus()
    return
  }

  const origin = active.getBoundingClientRect()
  const ox = origin.left + origin.width / 2
  const oy = origin.top + origin.height / 2
  let best = null
  let bestScore = Infinity

  for (const element of elements) {
    if (element === active) continue
    const rect = element.getBoundingClientRect()
    const dx = rect.left + rect.width / 2 - ox
    const dy = rect.top + rect.height / 2 - oy
    const primary = direction === 'left' ? -dx
      : direction === 'right' ? dx
        : direction === 'up' ? -dy : dy
    if (primary <= 2) continue
    const cross = direction === 'left' || direction === 'right' ? Math.abs(dy) : Math.abs(dx)
    const score = primary + cross * 1.65
    if (score < bestScore) {
      best = element
      bestScore = score
    }
  }

  if (best) {
    best.focus()
    best.scrollIntoView({ block: 'nearest', inline: 'nearest', behavior: 'smooth' })
  }
}

function activateFocused() {
  const active = document.activeElement
  if (active instanceof HTMLElement) active.click()
  else getSelectableElements()[0]?.focus()
}

function handleKeydown(event) {
  if (isTyping(event.target) && ['ArrowLeft', 'ArrowRight', 'ArrowUp', 'ArrowDown'].includes(event.key)) return

  const directions = {
    ArrowLeft: 'left',
    ArrowRight: 'right',
    ArrowUp: 'up',
    ArrowDown: 'down'
  }
  if (directions[event.key]) {
    event.preventDefault()
    document.body.classList.add('controller-mode')
    focusDirection(directions[event.key])
  } else if (event.key === 'Enter' && document.body.classList.contains('controller-mode')) {
    if (!isTyping(event.target)) {
      event.preventDefault()
      activateFocused()
    }
  } else if (event.key === 'Escape' && document.body.classList.contains('controller-mode')) {
    const back = document.querySelector('[data-controller-back], .menuButton')
    if (back instanceof HTMLElement) {
      event.preventDefault()
      back.click()
    }
  }
}

function pollGamepads() {
  const pads = navigator.getGamepads?.() ?? []
  const pad = [...pads].find(Boolean)
  if (pad) {
    const buttons = pad.buttons.map(button => button.pressed)
    const pressed = (index) => buttons[index] && !previousButtons[index]
    if (pressed(0)) activateFocused()
    if (pressed(1)) {
      const back = document.querySelector('[data-controller-back], .menuButton')
      if (back instanceof HTMLElement) back.click()
      else window.history.back()
    }
    if (pressed(9)) {
      const menu = document.querySelector('.menuButton')
      if (menu instanceof HTMLElement) menu.click()
    }

    const x = Math.abs(pad.axes[0] ?? 0) > 0.55 ? Math.sign(pad.axes[0]) : 0
    const y = Math.abs(pad.axes[1] ?? 0) > 0.55 ? Math.sign(pad.axes[1]) : 0
    const left = pressed(14) || (x < 0 && previousAxis.x >= 0)
    const right = pressed(15) || (x > 0 && previousAxis.x <= 0)
    const up = pressed(12) || (y < 0 && previousAxis.y >= 0)
    const down = pressed(13) || (y > 0 && previousAxis.y <= 0)
    const now = performance.now()
    if (now - lastMoveAt > 180) {
      if (left) { focusDirection('left'); lastMoveAt = now }
      else if (right) { focusDirection('right'); lastMoveAt = now }
      else if (up) { focusDirection('up'); lastMoveAt = now }
      else if (down) { focusDirection('down'); lastMoveAt = now }
    }
    previousAxis = { x, y }
    previousButtons = buttons
    document.body.classList.add('controller-mode')
  }
  animationFrame = requestAnimationFrame(pollGamepads)
}

onMounted(() => {
  document.addEventListener('keydown', handleKeydown)
  window.addEventListener('gamepadconnected', () => document.body.classList.add('controller-mode'))
  animationFrame = requestAnimationFrame(pollGamepads)
})

onBeforeUnmount(() => {
  document.removeEventListener('keydown', handleKeydown)
  cancelAnimationFrame(animationFrame)
})
</script>

<style>
body.controller-mode :is(a[href], button:not(:disabled), input:not(:disabled), select:not(:disabled), textarea:not(:disabled), [role="button"], [role="tab"], [tabindex]):focus {
  outline: 3px solid var(--accent-color, #ff0033) !important;
  outline-offset: 5px !important;
  box-shadow: 0 0 0 5px rgb(255 0 51 / 22%) !important;
  border-radius: 8px;
  scroll-margin: 8rem;
}

body.controller-mode {
  scroll-behavior: smooth;
}
</style>
