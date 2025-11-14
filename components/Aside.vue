<template>
    <aside class="bg-[#1E3A8A] w-[262px] h-[1084px] pt-[24px]">
        <div class="w-full h-[874px] p-[20px]">
            <div class="bg-[#142F7C] w-full h-full p-[16px] space-y-[8px] rounded-[10px]">
                <div v-for="asideItem of asideItems" :key="asideItem.id">
                    <div :class="['bg-[#1E3A8A] p-[12px] flex gap-x-[10px] items-center relative rounded-[8px]',
                        asideItem.id == 3 ? 'bg-white/20 rounded-b-none' : 'bg-[#1E3A8A] rounded-b-[8px]'
                    ]
                    ">
                        <img :src="asideItem.icon" alt="aside icon image" />
                        <small :class="['text-[#BDBDBD] text-[14px] leading-[100%]',
                            asideItem.id == 3 ? 'text-white' : 'text-[#BDBDBD]'
                        ]">
                            {{ asideItem.text }}</small>
                        <div v-if="asideItem.num == true"
                            class="bg-[#F97316] size-[20px] rounded-[16px] text-[#1E3A8A]
                            inline-flex justify-center items-center
                            text-[10px] font-extrabold !font-inter
                            absolute right-[40px] top-[12px]
                            "
                        >
                            5
                        </div>
                        <img v-if="asideItem.chevron == true"
                        class="size-[20px] absolute right-[12px] top-[12px]" 
                        src="/images/aside/chevron-down-white.svg" alt="chevron down white" />
                        <img v-if="asideItem.chevron == true && asideItem.id == 3"
                        class="size-[20px] absolute right-[12px] top-[12px]" 
                        src="/images/aside/chevron-down-not-gray.svg" alt="chevron down white" />
                    </div>
                    <div v-for="asideGroup of asideItem.subGroup"
                        class="relative bg-[#1E3A8A] w-full p-[12px]"
                    >
                        <div :class="['h-[36px] w-[166px] mx-auto flex items-center pl-[30px]',
                            asideGroup.id == 3 ? 'bg-white/20 rounded-[8px]' : ''
                        ]">
                            <small :class="['text-[#BDBDBD] text-[14px] leading-[100%]',
                                asideGroup.id == 3 ? 'text-white' : ''
                            ]">
                                {{ asideGroup.title }}</small>
                            <div v-if="asideGroup.num == true"
                                class="bg-[#F97316] size-[20px] rounded-[16px] text-[#1E3A8A]
                                inline-flex justify-center items-center
                                text-[10px] font-extrabold !font-inter
                                absolute right-[24px] top-[20px]
                                "
                            >
                                5
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            <div class="flex flex-col items-center mt-[92px]">
                <small class="bg-[#F9F9FA] text-[#0C1821] text-[12px] leading-[100%]
                    border-1 border-[#EAECF2] px-[8px] py-[4px] rounded-[20px] font-medium
                ">
                    Dev
                </small>
                <small class="text-white/70 mt-[16px] mx-[7px] text-[12px] font-semibold
                    leading-[140%]
                ">v2.0</small>
            </div>
        </div>

    </aside>
</template>

<script setup>
const asideItems = [
    {
        id: 1,
        text: 'Dashboard',
        icon: '/images/aside/dashboard-icon.svg',
        num: false,
        chevron: false,
    },
    {
        id: 2,
        text: 'Users',
        icon: '/images/aside/users-icon.svg',
        num: true,
        chevron: true,
    },{
        id: 3,
        text: 'All Listings',
        icon: '/images/aside/listings-icon.svg',
        chevron: true,
        subGroup: [
            {
                id: 1,
                title: 'Delivery Jobs',
                num: true
            },
            {
                id: 2,
                title: 'Delivery Offers',
                num: false
            },
            {
                id: 3,
                title: 'Marketplace',
                num: true
            }
        ]
    },{
        id: 4,
        text: 'Flex Reward',
        icon: '/images/aside/flex-reward-icon.svg',
        num: false,
        chevron: false
    },{
        id: 5,
        text: 'Disputes',
        icon: '/images/aside/disputes-icon.svg',
        num: false,
        chevron: false
    },{
        id: 6,
        text: 'Transactions',
        icon: '/images/aside/transactions-icon.svg',
        num: false,
        chevron: true
    },{
        id: 7,
        text: 'User Support Ticket',
        icon: '/images/aside/user-support-ticket-icon.svg',
        num: false,
        chevron: false
    },{
        id: 8,
        text: 'Settings',
        icon: '/images/aside/settings-icon.svg',
        num: false,
        chevron: true
    },{
        id: 9,
        text: 'User Support Ticket',
        icon: '/images/aside/user-support-ticket-icon.svg',
        num: false,
        chevron: false
    },{
        id: 10,
        text: 'Blog & Broadcast',
        icon: '/images/aside/group-icon.svg',
        num: false,
        chevron: false
    }, {
        id: 11,
        text: 'Templates',
        icon: '/images/aside/group-icon.svg',
        num: false,
        chevron: false
    },{
        id: 12,
        text: 'Audit Logs',
        icon: '/images/aside/group-icon.svg',
        num: false,
        chevron: false
    }
]
</script>