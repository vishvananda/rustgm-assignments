include ../scripts/student-assignment.mk

test: test-native
.PHONY: test-native
ifeq ($(origin RUSTGM_TEST_APP),file)
test-native: all
endif
test-native:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa40-unwind -- $(PYTHON) "$(ROOT)/scripts/check_pa40_unwind.py" --app "$(abspath $(RUSTGM_TEST_APP))"
