#!/usr/bin/env bash

set -e

CMD="$1"
PROFILE="$2"

function require_root() {
  if [[ $EUID -ne 0 ]]; then
    echo "⚠️  This action requires sudo/root"
    exit 1
  fi
}

function status() {
  echo "🔎 Active tuned profile:"
  tuned-adm active
}

function list_profiles() {
  echo "📋 Available tuned profiles:"
  tuned-adm list
}

function set_profile() {
  if [[ -z "$PROFILE" ]]; then
    echo "❌ No profile specified"
    echo "Usage: $0 set <profile>"
    exit 1
  fi

  require_root
  echo "⚙️  Setting tuned profile to: $PROFILE"
  sudo tuned-adm profile "$PROFILE"
  echo "✅ Done"
  tuned-adm active
}

function help() {
  echo "Usage: $0 <command>"
  echo ""
  echo "Commands:"
  echo "  status        Show active profile"
  echo "  active        Show active profile"
  echo "  list          List all profiles"
  echo "  set <profile> Set active profile"
  echo "  help          Show this help"
}

case "$CMD" in
  status|active)
    status
    ;;
  list)
    list_profiles
    ;;
  set)
    set_profile
    ;;
  help|"")
    help
    ;;
  *)
    echo "❌ Unknown command: $CMD"
    help
    exit 1
    ;;
esac
