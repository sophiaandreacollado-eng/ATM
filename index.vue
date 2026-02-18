<script>
import DepositModal from '../Modals/DepositModal.vue';
import WithdrawModal from '../Modals/WithdrawModal.vue';
import BalanceModal from '../Modals/BalanceModal.vue';

export default {
    components: {
        DepositModal,
        WithdrawModal,
        BalanceModal

    },


    data() {
        return {
            yourbalance: "",
            deposit: "",
            input1: "",
            input2: "",
            name: "",
            password: "",
            loginform: true,
            menuform: false,
            balanceform: false,
            withdrawform: false,
            LogoutBtn: false,
            showDepositModal: false,
            showWithdrawModal: false,
            showBalanceModal: false,
            myBalance: 0
        }
    },
    methods: {
        login() {

            if (this.name === "Andrea" && this.password === "12345") {
                this.loginform = false;
                this.menuform = true;
                alert('Login successfully!')
            } else {
                alert("incorrect username or password");
            }
        },
        balance() {
            this.balanceform = true;
            this.loginform = false;
            this.menuform = false;
            this.showBalanceModal = true;
        },
        Return() {
            this.showDepositModal = false;
            this.loginform = false;
            this.menuform = true
            this.showBalanceModal = false;
            this.showWithdrawModal = false;
        },
        Depositform() {
            this.showDepositModal = true
            this.loginform = false;
            this.menuform = false
        },
        Deposit() {
            alert('Deposit Successfully!')
            this.yourbalance = this.input1;
        },
        Withdraw() {
            this.showDepositModal = false
            this.loginform = false;
            this.menuform = false;
            this.showWithdrawModal = true;
        },
        Logout() {
            this.showDepositModal = false
            this.loginform = false;
            this.menuform = false;
            this.withdrawform = true;
            this.name = "";
            this.password = "";
        },
        closeDeposit() {
            this.showDepositModal = false;
            this.menuform = true;
        },
        handleDepositAmount(amount) {
            const depositValue = Number(amount);
            if (!depositValue <= 0) {
                this.myBalance += depositValue;
                console.log(this.myBalance);
                this.showDepositModal = false;
                this.menuform = true;
            } else {
                alert('invalid number')
                alert('succesfully withdraw')
            }
        },
        handleWithdrawAmount(amount){
            const withdrawValue = Number(amount);
            if (!withdrawValue <= 0) {
                this.myBalance -= withdrawValue;
                console.log(this.myBalance);
                this.Return();
            } else {
                alert('invalid number')
                alert('succesfully withdraw')
            }
        }
    }
}
</script>

<template>
    <div v-if="loginform" class="h-80 w-100 bg-red-200 rounded-xl ml-160 mt-50">
        <!-- <img class="h-9 mt-10" src="bpi.png" alt=""> -->
        <h1 class="text-center text-2xl text-red-500 font-bold">Bank Account</h1>
        <input v-model="name" class="h-15 w-80 bg-red-200 rounded-lg ml-11 mt-5" placeholder="Enter name" type="text">
        <input v-model="password" class="h-15 w-80 bg-red-200 rounded-lg ml-11 mt-5" placeholder="Enter password"
            type="text">
        <button @click="login"
            class="h-10 w-30 bg-red-600 rounded-lg ml-35 font-bold mt-5 hover:bg-red-300 ml-25 cursor-pointer">Login</button>
    </div>
    <div v-if="menuform" class="h-60 w-100 bg-red-200 ml-160 mt-5 rounded-xl mt-55">
        <div class="ml-20 gap-10">
            <button @click="Depositform"
                class="pl-0 h-14 w-30 bg-red-500 rounded-lg hover:bg-red-300 mt-10 font-bold cursor-pointer text-2xl">Deposit</button>
            <button @click="Withdraw"
                class="h-14 w-30 bg-red-500 rounded-lg hover:bg-red-300 mt-10 font-bold ml-5 cursor-pointer text-2xl">Withdraw</button>
        </div>
        <div class="ml-20">
            <button @click="balance"
                class="h-14 w-30 bg-red-500 rounded-lg hover:bg-red-300 mt-10 font-bold cursor-pointer text-2xl">Balance</button>
            <button @click="Logout"
                class="h-14 w-30 bg-red-500 rounded-lg hover:bg-red-300 mt-10 font-bold ml-5 cursor-pointer text-2xl">Log
                Out</button>
        </div>
        <!-- <div v-if="balanceform" class="h-70 w-100 bg-red-300 ml-160 rounded-lg mt-50">
            <h1 class="text-center text-black font-bold text-3xl italic">Balance</h1>
            <span> Your Balance:</span>
            <button @click="Return"
                class="h-15 w-30 bg-red-700 rounded-lg  cursor-pointer   mt-25 hover:bg-red-400 font-semibold">Return</button>
        </div> -->
        
    </div>
    <DepositModal v-if="showDepositModal" @close="Return" @depositedAmount="handleDepositAmount" />
    <WithdrawModal v-if="showWithdrawModal" @close="Return" @withdrawnAmount="handleWithdrawAmount"/>
    <BalanceModal v-if="showBalanceModal" @close="Return" :myBalance="myBalance" />

</template>
