include ../scripts/student-assignment.mk

test: test-driver
.PHONY: test-driver
ifeq ($(origin RUSTGM_TEST_APP),undefined)
test-driver: all
endif
test-driver:
	$(PYTHON) "$(ROOT)/scripts/grade_pa34_driver.py" --app "$(abspath $(RUSTGM_TEST_APP))"
